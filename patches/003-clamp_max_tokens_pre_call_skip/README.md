# 003 — clamp_max_tokens_pre_call_skip

With `enable_pre_call_checks: true`, the router's context-window pre-check
estimates prompt tokens with a generic encoding (no chat template) and can
over-count roughly 2x against a vLLM backend's own tokenizer, rejecting prompts
that actually fit.

Deployments with `clamp_max_tokens` true enforce the window at the backend —
vLLM keeps the prompt whole and clamps the output budget to the remaining
headroom — so the backend tokenizer is the context authority. This patch skips
the estimate for those deployments and lets vLLM's own 400 carry the
authoritative count. A client-sent `clamp_max_tokens` overrides the deployment
default, including `false` (which re-enables the check).

- Base: litellm v1.112.3
- File: `litellm/router_rust/steps/precall.py`
- Patch: `clamp_max_tokens_pre_call_skip.diff` (`patch -p1` / `git apply`,
  from the litellm source root)

## Applying

    git clone --depth 1 --branch v1.112.3 https://github.com/BerriAI/litellm
    cd litellm
    git apply /path/to/003-clamp_max_tokens_pre_call_skip/clamp_max_tokens_pre_call_skip.diff

Then mount the resulting file read-only over the module path in the proxy
image:

    - ./litellm/router_rust/steps/precall.py:/app/.venv/lib/python3.13/site-packages/litellm/router_rust/steps/precall.py:ro

Derive the site-packages path from the image rather than trusting the Python
version above:

    docker run --rm --entrypoint /app/.venv/bin/python <image> \
      -c 'import litellm, os; print(os.path.dirname(litellm.__file__))'

Restart the proxy after mounting — mounted files take effect on container
start only.

## Notes

Where the check lives changed at v1.111.0, when the router was rewritten:
litellm/router.py shrank from ~13k lines to a thin delegating shell, and the
pre-call logic moved to `litellm/router_rust/steps/precall.py`. The Rust core
(`litellm/rust/crates/router-core/src/precall.rs`) makes the keep-or-drop
decision, but it asks the Python host for the facts through
`RouterHost::pre_call_facts`.

Those facts are built in `PreCallFacts.__init__`, which computes a `_windows`
map of declared context windows. That map is the single choke point: it feeds
both the Python `over_window` mirror and the Rust decision, and `_needs_count()`
consults it before any token counting happens. So the patch adds
`_clamp_max_tokens_enabled(deployment, request)` and, in the window build, sets
the window to `None` for deployments whose effective `clamp_max_tokens` is true.
A `None` window means the deployment is never dropped for size and is never
counted — the estimate (the expensive, wrong part) is skipped entirely, not just
its comparison.

Client-over-deployment precedence is preserved: a request that sends
`clamp_max_tokens` explicitly wins over the deployment default in both
directions, so `false` re-enables the check for a clamped deployment.

`clamp_max_tokens` needs to be in a deployment's `allowed_openai_params` for a
client override to survive litellm's request-parameter allowlist.
