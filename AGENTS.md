# Workspace Rules

- **Automatic Link Resolution**: Whenever you encounter a URL/web link in the user's prompt or files that is relevant to the current task, you MUST automatically retrieve and view the full content of that page (using the `read_url_content` tool or a `browser_subagent`) rather than treating it as just a text URL or asking the user to provide its contents.
