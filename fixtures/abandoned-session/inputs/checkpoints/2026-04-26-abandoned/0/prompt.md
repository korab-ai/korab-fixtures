# Prompt

Refactor `src/handler.ts` to extract the retry loop into its own helper. The
loop is duplicated in two places and we want a single `withRetry()` wrapper.
