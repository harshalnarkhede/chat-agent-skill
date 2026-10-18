# Hands Off

An agent skill that puts your coding agent in talk-only mode (`/chat`). Answer questions and plan/discuss, but do not write/modify code or run commands.

## What it does

Restricts the agent to acting strictly as a conversational chatbot. Ideal for:
- Asking general or repository-specific questions.
- High-level system planning or architecture brainstorming.
- Reviewing code without accidentally editing or modifying any scripts.

When active, all code-writing, file-modifying, image-generating, or terminal-running tools are blocked. The agent will only use reading/searching tools (`view_file`, `list_dir`, `grep_search`) to reference relevant code context.

## Installation

Run this command from the root of your repository to clone and install the chat skill:

```bash
git clone https://github.com/harshaldevvv/hands-off.git .agents/skills/chat
```

## How to invoke

```
/chat              # Enter chatbot-only mode
```

## Privacy

Hands Off is a plain instruction file (`SKILL.md`) that your agent reads. It contains no code, runs nothing and
sends nothing anywhere.

## License and disclaimer

Hands Off is free, open source under the [MIT License](LICENSE). Improvements are welcome as issues or pull
requests.

It is provided as is, without warranty of any kind. A skill guides the agent but does not technically block
tools: for a hard guarantee, also use your agent's own permission or read-only settings.

Made by [harshal.dev](https://harshal.dev).
