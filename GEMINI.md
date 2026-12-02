# Plagiarism Checker X

Tools from the `plagiarism-checker-x` MCP server:

- `check_plagiarism` and `check_ai_detection` start a check and return a `scan_id` at once. Each check spends words from the user's Plagiarism Checker X plan.
- `get_check_result` returns the result for a `scan_id`. Call it until the check is done, waiting as long as it says between calls.
- `get_words_left` shows how many words the user has left.

Always give the user the report link from the result.

The first time, sign in with `/mcp auth plagiarism-checker-x`.
