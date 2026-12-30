
[Maximizing the value of your Claude Code sessions](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions). [hn](https://news.ycombinator.com/item?id=49300800).

> Add quiet flags to noisy commands, or run them in a subagent. Command output is added to the conversation just like a file, and stays there for the rest of the session.

> Run /context once in a fresh session. It shows what's loaded (CLAUDE.md, MCP tool definitions), so you can cut out anything unnecessary.

> /compact before you take a break from your keyboard. The prompt cache expires after an hour, and summarizing a conversation is much cheaper while it's still cached.

[programming with Claude playlist](https://www.reddit.com/r/ClaudeAI/comments/1vw0osz/anthropic_uploaded_8_hours_of_talks_from_code_w/)

```
/doctor prompt-audit
```

[You should know](https://fixter.dev/blog/cc-plugin-you-should-know). [What are mods](https://code.claude.com/docs/en/plugins/mods/overview). [
Guard or change a tool call](https://code.claude.com/docs/en/plugins/mods/events#guard-or-change-a-tool-call). [Follow a turn](https://code.claude.com/docs/en/plugins/mods/events#follow-a-turn).

> A turn is everything Claude does in answer to one prompt. Handle turn.start

> Step into a tool call or a request: for example, hold a tool call while you ask the user a question, answer it without running the tool, or send one request to a different model. See Guard or change a tool call and Follow a turn.

> Claude Code’s existing hooks also run on events, as a shell command, HTTP request, or prompt you configure in a settings file. A mod’s handlers are functions that run inside Claude Code instead. Claude Code calls both kinds hooks: on these pages, “hook” means a mod’s handler, and the settings-file kind is a “settings hook”

```
/plugin enable cc-plugin-you-should-know@builtin
```



