---
name: perfloop
description: Work with Perfloop, which finds performance problems, bugs and security flaws in the user's code and proves changes. Use when the user asks about Perfloop Cases or the Perfloop Inbox, or wants a branch or pull request checked for these problems.
---

# Perfloop

Perfloop finds performance problems, bugs and security flaws in the user's code.
Perfloop measures each performance change it proposes against the original code.
A bug fix or security repair must show a stated assertion failing on the original
code and holding after the change. A Case is Perfloop's record of one finding
and the work on it. Perfloop opens pull requests. It cannot approve, merge or
deploy. Security work is not on in every workspace, and each repo has its own
Security work switch in Setup; https://perfloop.ai/docs/work/security says
where it is available.

You use Perfloop through its hosted MCP server.

## Connect

1. The user: get a Perfloop account. Sign up at https://perfloop.ai, or accept
   an invitation to a workspace.
2. An Admin, in Setup in the Perfloop app (not you): connect a code host, such
   as GitHub.
3. You: add the remote MCP server `https://app.perfloop.ai/mcp` with the
   Streamable HTTP transport. Do not add an API key or an `Authorization`
   header.
4. Your MCP client opens the sign-in page itself, using the server's OAuth
   metadata. The user signs in with their Perfloop account in the browser.
5. An Admin selects the repos Perfloop works on in Setup. For GitHub repos,
   when the signed-in user is an Admin, you can select them with the
   server's repository tools instead. Selecting can start paid work, so ask
   first.

The steps for each coding agent are at https://perfloop.ai/docs/work/mcp.

## Use

- The server's instructions and its guide resource give each job as tool
  calls, in order. Follow the guide for the job the user asked for, and do
  only that job.
- Tools that start work say so in their descriptions, because that work is
  paid from the workspace's Usage balance. Ask the user before you call one.
- Report results as the tools return them, with the Case link. Do not invent
  numbers.
- Do not put a security finding or its fix in a public pull request, issue
  or comment. Tell the user to download the fix from the Case and, if someone
  else maintains the repo, send it to them privately. Read
  https://perfloop.ai/docs/work/security first.
