# Perfloop

Always-on engineering. Every change proven.

Perfloop works on your codebase in the background. It finds deep performance
problems, bugs and security flaws, fixes them, and opens a pull request with the
proof attached. You set the goals. Your team reviews it like any other pull
request. Perfloop measures each performance change it proposes against the
original code. A bug fix or security repair must show a stated assertion failing
on the original code and holding after the change. This repository connects
your coding agent to Perfloop's MCP server at `https://app.perfloop.ai/mcp`.

With the MCP server connected, your agent can submit a branch or a pull request
and read the ranked hypotheses Perfloop finds on the change: unproven possible
problems. A Case is Perfloop's record of one finding and the work on it.
Your agent can read a Case and its evidence, start or stop that work, and send
Perfloop feedback on it. Depending on the repo's Autonomy setting, Perfloop
either opens pull requests itself or holds them in the Inbox for approval. It
cannot approve or merge one, and it cannot deploy.

Security work is defensive: Perfloop finds security flaws in the repos you
connect and proves fixes for them. It is not on in every workspace, and each repo has
its own Security work switch in Setup; the
[Security guide](https://perfloop.ai/docs/work/security) says where it is
available. Keep a security finding out of public pull
requests and issues: download the fix from the Case and send it privately to the
repo's maintainers. Read the Security guide before sharing a finding.

## First run

1. Get a Perfloop account at [perfloop.ai](https://perfloop.ai), or accept an
   invitation to a workspace.
2. An Admin connects a code host, such as GitHub, in Setup in the Perfloop
   app.
3. Install this plugin in your agent (below) and sign in with your Perfloop
   account.
4. An Admin selects repos in Setup. For GitHub repos, an Admin can instead
   ask the agent to select them after signing in. Perfloop works only on
   selected repos.
5. Ask your agent to check and triage what Perfloop is finding in your code.

## Install

Claude Code:

```sh
claude plugin marketplace add perfloop/plugins
claude plugin install perfloop@perfloop
```

Then run `/mcp` and sign in to `perfloop`.

Codex:

```sh
codex plugin marketplace add perfloop/plugins
codex plugin add perfloop@perfloop
codex mcp login perfloop
```

Cursor: [Add to Cursor](https://cursor.com/install-mcp?name=perfloop&config=eyJ1cmwiOiJodHRwczovL2FwcC5wZXJmbG9vcC5haS9tY3AifQ%3D%3D),
then authenticate `perfloop` under Settings, Tools & MCP.

VS Code with GitHub Copilot: [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=perfloop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.perfloop.ai%2Fmcp%22%7D),
then start the server and sign in when VS Code asks.

Every other agent: the steps are at
[perfloop.ai/docs/work/mcp](https://perfloop.ai/docs/work/mcp).

## What this plugin sends

The plugin holds no code and no credential. It tells your agent where the
Perfloop MCP server is, and its skill tells the agent how to use it. Your agent
signs in through Perfloop's sign-in page at `auth.perfloop.ai`, then sends its
tool calls and their arguments to `app.perfloop.ai`. Perfloop does not receive
your conversation history. Your role in the workspace decides what the agent can
read or change, and every write is recorded under your account. Tools that start
work say so, because that work uses the workspace's Usage balance.

[Privacy](https://perfloop.ai/privacy) · [Terms](https://perfloop.ai/terms) ·
[Security](https://perfloop.ai/security) · [Support](https://perfloop.ai/contact)
