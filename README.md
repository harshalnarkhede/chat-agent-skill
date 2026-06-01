# chat

Chatbot-only mode. Answer questions and plan/discuss, but do not write/modify code or run commands.

## What it does

Restricts the agent to acting strictly as a conversational chatbot. Ideal for:
- Asking general or repository-specific questions.
- High-level system planning or architecture brainstorming.
- Reviewing code without accidentally editing or modifying any scripts.

When active, all code-writing, file-modifying, image-generating, or terminal-running tools are blocked. The agent will only use reading/searching tools (`view_file`, `list_dir`, `grep_search`) to reference relevant code context.

## How to invoke

```
/chat              # Enter chatbot-only mode
```
