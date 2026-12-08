# 002 — anthropic_vllm_passthrough_params

The `AnthropicMessagesRequest` TypedDict did not include vLLM-specific
parameters, so `enable_thinking`, `thinking_token_budget` and friends were
stripped from requests going through the Anthropic-format endpoint
(`/v1/messages`). This patch adds seven optional fields to the type so those
parameters pass through to the vLLM backend.

- Base: litellm v1.112.3
- File: `litellm/types/llms/anthropic.py`
- Patch: `anthropic_vllm_passthrough_params.diff` (`patch -p1` / `git apply`,
  from the litellm source root)

## Applying

    git clone --depth 1 --branch v1.112.3 https://github.com/BerriAI/litellm
    cd litellm
    git apply /path/to/002-anthropic_vllm_passthrough_params/anthropic_vllm_passthrough_params.diff

Then mount the resulting file read-only over the module path in the proxy
image:

    - ./litellm/types/llms/anthropic.py:/app/.venv/lib/python3.13/site-packages/litellm/types/llms/anthropic.py:ro

Derive the site-packages path from the image rather than trusting the Python
version above:

    docker run --rm --entrypoint /app/.venv/bin/python <image> \
      -c 'import litellm, os; print(os.path.dirname(litellm.__file__))'

Restart the proxy after mounting — mounted files take effect on container
start only.

## Notes

Fields added: `chat_template_kwargs`, `enable_thinking`, `preserve_thinking`,
`thinking_token_budget`, `min_p`, `presence_penalty`, `repetition_penalty`. The
type is only a request-shape allowlist; whether a parameter is forwarded is
governed by `allowed_openai_params` on each deployment.

Annotate `chat_template_kwargs` as `dict[str, object] | None`, not
`dict[str, Any] | None`. This module stopped importing `typing.Any` (it imports
only `Final`, `Literal`, `TypeAlias`), and `TypedDict` annotations are evaluated
at class creation, so an `Any` reference raises `NameError` when
`litellm.types.llms.anthropic` is first imported — a proxy that dies at startup
rather than at request time. Match the surrounding fields, which all use
`object`. A diff can apply cleanly with zero fuzz and still be wrong this way:
`patch` checks text context, not names.

Verification that the fields actually reach the backend: send `/v1/messages` to
a thinking-capable hosted-vLLM deployment twice, once bare and once with
`chat_template_kwargs: {"enable_thinking": false}`. With the patch the second
response carries only a `text` block; without it the field is stripped before
the request is built and the response still carries a `thinking` block.
