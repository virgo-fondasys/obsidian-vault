## Thinking Note
Thinking has two mode Adaptive and Extended

- For Claude Opus 4.6 and Sonnet 4.6, use [adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) (`thinking: {type: "adaptive"}`) with the [effort parameter](https://platform.claude.com/docs/en/build-with-claude/effort) instead of the manual thinking mode described on this page. The manual (extended) `thinking: {type: "enabled", budget_tokens: N}` configuration is deprecated on Opus 4.6 and will be removed in a future model release.

- For others models still support extended thinking
- Interleaved thinking is automatically enabled when using [adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking).
- Interleaved thinking is only supported for [tools used via the Messages API](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview).
- Adaptive thinking is the recommended way to use [extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) with Claude Opus 4.6 and Sonnet 4.6. Instead of manually setting a thinking token budget, adaptive thinking lets Claude dynamically determine when and how much to use extended thinking based on the complexity of each request.

## Budget Tokens Rule
`budget_tokens` must be set to a value less than `max_tokens`

## PDF Support
- Check PDF requirements, claude works with any standard PDF. However, you should ensure your request size meets these requirements when using PDF support:

| Requirement               | Limit                                  |
| ------------------------- | -------------------------------------- |
| Maximum request size      | 32MB                                   |
| Maximum pages per request | 100                                    |
| Format                    | Standard PDF (no passwords/encryption) |

