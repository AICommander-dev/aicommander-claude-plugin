# AI Commander for Claude

![AI Commander icon](./.claude-plugin/icon.png)

AI Commander lets Claude work on computers you own: check which machines are
online, run shell commands, start and watch long-running background jobs, see
a desktop's screen, and move files on or off a machine. Each machine runs the
AI Commander agent, which keeps one outbound connection to the relay, so you
open no inbound ports and need no SSH access or VPN.

This plugin bundles two things:

- **The AI Commander connector.** It points Claude at the hosted MCP server
  `https://aicommander.dev/mcp`. You sign in through OAuth the first time
  Claude uses a tool.
- **The `remote-machines` skill.** It teaches Claude how to pick the right
  machine, choose between a quick command and a background job, write the right
  shell dialect for Linux, macOS and Windows, and confirm destructive actions
  with you first.

## Get started

1. Install the AI Commander agent on a machine from <https://aicommander.dev>.
2. Add the machine to your account in the
   [dashboard](https://aicommander.dev/dashboard/).
3. Install this plugin and ask Claude something like:
   - "List my AI Commander machines and show which are online."
   - "Check disk usage on office-pc."
   - "Start the training script on my GPU box as a background job and show me
     the first log lines."

## Tools

| Tool | What it does |
| --- | --- |
| `list_machines` | Lists the machines on your account with platform, online state and GPUs |
| `session_status` | Checks one machine |
| `remote_exec` | Runs a shell command and returns its output |
| `remote_job_start`, `remote_job_list`, `remote_job_status`, `remote_job_logs`, `remote_job_cancel` | Run and manage background jobs that outlive the conversation |
| `remote_screenshot` | Captures the screen of a macOS or Windows desktop with screen sharing enabled |
| `remote_pull`, `remote_push` | Transfer files off and onto a machine (included in paid plans) |

## What this plugin runs and sends

- The plugin contains no executable code, hooks or scripts. It ships a
  manifest, an MCP server entry, one skill file, an icon and a license.
- It connects to one service, `https://aicommander.dev/mcp`, operated by Coder
  AI. Tool calls carry the machine identifier, the command or file path you
  asked for, and its arguments. Results carry the command output, job logs,
  machine details or file links.
- Commands run on your machine with the permissions of the account the agent
  runs as. They can change or delete data, so Claude is instructed to confirm
  the target and effect with you before destructive actions.
- The plugin stores no credentials. Authentication is OAuth with PKCE against
  `aicommander.dev`.

See the [privacy policy](https://aicommander.dev/privacy/) for how AI Commander
handles data, and contact [support](https://aicommander.dev/support/) or
`support@coderai.dev` for help.

## Install in Claude Code

```sh
claude plugin marketplace add AICommander-dev/aicommander-claude-plugin
claude plugin install aicommander@aicommander
```

Inside a session the same steps are `/plugin marketplace add
AICommander-dev/aicommander-claude-plugin` and `/plugin install
aicommander@aicommander`. Start a new session afterwards. Claude opens the
sign-in page the first time it uses an AI Commander tool; you can also run
`/mcp` and choose **Authenticate**.

## License

MIT. See [LICENSE](./LICENSE).
