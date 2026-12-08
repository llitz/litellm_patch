# litellm patches

Local modifications to the [LiteLLM](https://github.com/BerriAI/litellm) proxy
image, delivered as diffs against the pinned upstream source plus a set of
request-hook callbacks — no fork.

Upstream consolidated its published images into one non-root image at v1.111.0
(PR #43332): `ghcr.io/berriai/litellm` is now the non-root image (`USER
65532:65532`, entrypoint `/app/docker-entrypoint.sh`) and
`ghcr.io/berriai/litellm-non_root` stopped publishing after v1.110.4. Pin a
bare `v<major>.<minor>.<patch>` tag of `berriai/litellm`; never build a patched
image from a moving tag such as `main-stable`, which cannot be reconciled
against version-specific diffs.

**Compatibility: litellm v1.112.3.** Every patch below is a diff against the
stock `v1.112.3` tag and was verified to apply cleanly to it with zero fuzz.
Per-item notes state the version each item was originally written and tested
against; after an image upgrade, re-check each patch against the new stock
source.

## What's here

Two kinds of modification:

- `patches/` — diffs against litellm source modules, one numbered directory per
  patch. Each directory holds the `.diff` plus a README describing the problem,
  the root cause, and how to apply it.
- `callbacks/` — request-hook files loaded via `litellm_settings.callbacks`,
  one numbered directory per callback. These are complete, self-contained files
  you mount as-is; no litellm source is modified.

## patches/

| Patch | File modified | Base |
|---|---|---|
| `002-anthropic_vllm_passthrough_params` | `litellm/types/llms/anthropic.py` | v1.97.0, re-verified on v1.112.3 |
| `003-clamp_max_tokens_pre_call_skip` | `litellm/router_rust/steps/precall.py` | v1.100.0, re-verified on v1.112.3 |

**Two patches.** Each applies cleanly to pristine stock `v1.112.3` on its own,
and they touch different files, so there is no required order: applying them in
either sequence produces byte-identical source. Apply the subset you need.

Three earlier patches are retired because upstream absorbed them:

- `001-alias_token_count` — commit `0a81c6d3a8e` resolves `model_group_alias`
  to its target group at the caller that builds the `/v1/models` entry, so
  alias rows publish the target's token limits without a local patch.
- `004-hosted_vllm_keep_reasoning_content` — PR #43599 (commit `657bb777fa`,
  shipped in v1.106.0) keeps string `reasoning_content` on replayed assistant
  messages.
- `005-model_info_access_groups` — commit `bdd80781f27` (PR #32599) added
  `_get_v1_model_info_allowed_model_names_with_access_groups`, which delegates
  the restricted-caller branch of `/model/info` to
  `get_available_models_for_user`, the same resolver `/v1/models` uses, so DB
  access-group grants are expanded in both listings.

To build a patched tree:

    git clone --depth 1 --branch v1.112.3 https://github.com/BerriAI/litellm
    cd litellm
    git apply /path/to/patches/002-anthropic_vllm_passthrough_params/anthropic_vllm_passthrough_params.diff
    git apply /path/to/patches/003-clamp_max_tokens_pre_call_skip/clamp_max_tokens_pre_call_skip.diff

`patch -p1 -F0` works equivalently, and `-F0` (zero fuzz) is the stricter check:
it fails rather than silently accepting drifted context. Then either mount the
resulting files read-only over their module paths (see Mounting) or apply the
diffs at image build time so the image tag itself pins what was patched.

## callbacks/

| Callback | Problem it fixes | Base |
|---|---|---|
| `001_zai_thinking_fix` | `thinking` / `reasoning_effort` dropped for Z.AI models | v1.97.0, verified v1.112.3 |
| `002_team_prompt_params` | per-team system prompt injection + parameter locking | v1.98.0, verified v1.112.3 |
| `003_usage_details_patch` | `cached_tokens` lost on live streaming usage | v1.98.x, verified v1.112.3 |
| `004_cache_hit_usage_details` | usage details lost on cache-hit stream replay | v1.100.0, verified v1.112.3 |
| `005_chatgpt_session_affinity` | ChatGPT prompt cache never hits: per-request random `session_id` shard | v1.102.1, verified v1.112.3 |
| `006_catalog_fix` | Provider catalog advertises models the subscription backends reject; `openai/*` wildcard expands to phantom models | v1.102.1, verified v1.112.3 |

`003` and `004` are complementary: 003 covers the live streaming path (usage
arriving from the provider), 004 the cache-hit replay path (usage rebuilt from
the cached dict). Both are needed for full cache information on streaming
responses.

`005_chatgpt_session_affinity` is a self-contained callback — it modifies no
litellm source and needs no mount beyond `/app/callbacks/`. It restores
deterministic ChatGPT prompt-cache hits with no client configuration: as a
deployment hook it fires only for resolutions to
`custom_llm_provider == "chatgpt"`, on both the Responses API route and the
chat-completions bridge, assigning a stable per-conversation `session_id`
(explicit header → valid `prompt_cache_key` → sha256 of the conversation's
stable prefix). Enable it with the registration line in "Deploying callbacks"
below and restart; see `callbacks/005_chatgpt_session_affinity/README.md` for
the verification probe. Drop it when upstream PR #42014 or #37280 lands in
the deployed image.

`006_catalog_fix` is a self-contained callback — it modifies no litellm
source and needs no mount beyond `/app/callbacks/`. Litellm's bundled
provider catalog (`litellm.model_cost`, `litellm.models_by_provider`)
advertises every model a provider *could* serve, so subscription-gated
backends surface phantom entries: the ChatGPT Codex backend rejects several
`chatgpt/` entries (400 "not supported when using Codex"), the z.ai coding
endpoint rejects some `zai/` entries (error 1220), and an `openai/*` wildcard
key expands to the public-API catalog this deployment never serves. Wildcard
deployments enrich `/model/info` from these structures, so phantoms show up as
"available" and then fail on every real request. The callback prunes the
known-dead entries (`DEAD_BY_PROVIDER`) at import time and empties the `openai`
provider set, so each provider wildcard advertises only models the plan
actually serves; only models dead on *every* plan are listed, and pricing is
untouched (deployment costs ride on `litellm_params`). The handle is a no-op
`CustomLogger` instance — the callback loader requires one. The bundled catalog
changes with every release, so re-check `DEAD_BY_PROVIDER` after image
upgrades or plan changes: upstream may add entries (new phantoms to prune),
remove them, or start serving one you pruned. Enable it with the registration
line in "Deploying callbacks" below and restart; see
`callbacks/006_catalog_fix/README.md` for the verification recipe.

## Mounting

The site-packages path embeds the image's Python version; derive it from the
image rather than hardcoding it, because a stale path silently becomes a
directory mount instead of a file. To resolve it:

    docker run --rm --entrypoint /app/.venv/bin/python <image> \
      -c 'import litellm, os; print(os.path.dirname(litellm.__file__))'

    volumes:
      - ./litellm/types/llms/anthropic.py:/app/.venv/lib/python3.13/site-packages/litellm/types/llms/anthropic.py:ro
      - ./litellm/router_rust/steps/precall.py:/app/.venv/lib/python3.13/site-packages/litellm/router_rust/steps/precall.py:ro
      - ./callbacks/:/app/callbacks/:ro

Mounted files take effect on container start — restart the proxy after changing
them. Mounts shadow the image's files entirely: after pulling a new image,
re-check each patch still applies, or drop the mount if upstream fixed the
issue. If you clear `__pycache__` entries for patched modules, match the
bytecode tag to the image's own Python (e.g. `cpython-313`). When patching in a
Dockerfile as root, restore ownership to the image's runtime user (`65532:65532`
on current images) so the container can still read what you wrote.

## Deploying callbacks

1. Copy the hook file(s) into a directory mounted at `/app/callbacks/`
   (read-only), keeping flat names.

2. Register each hook in the litellm config. Entries are
   `callbacks.<module>.<instance>` strings, resolved relative to the config
   file's directory:

       litellm_settings:
         callbacks:
           - "callbacks.zai_thinking_hook.zai_thinking_hook_instance"
           - "callbacks.team_prompt_params_hook.team_prompt_params_hook_instance"
           - "callbacks.usage_details_patch.usage_details_patch"
           - "callbacks.cache_hit_details_patch.cache_hit_details_patch"
           - "callbacks.chatgpt_session_affinity_hook.chatgpt_session_affinity_hook_instance"
           - "callbacks.catalog_fix.catalog_fix"

   No `__init__.py` is needed; each hook file must be self-contained (litellm +
   stdlib imports only, no cross-imports between hook files). Callbacks load at
   startup — restart to activate.

## Notes

- `supported_openai_params` shown by `/v1/model/info` comes from litellm's
  bundled catalog (advisory). Request-parameter forwarding is governed by
  `allowed_openai_params` on each deployment.
- Streaming usage with `cached_tokens` requires clients to send
  `stream_options: {"include_usage": true}`.
- `debug/` holds diagnostic tooling for the proxy (on-demand asyncio task stack
  dumper, streaming-usage repro script). Not loaded by default.

## Disclaimer

These patches were written by local LLMs with only overall guidance on how,
where and what to patch. Use at your own risk.
