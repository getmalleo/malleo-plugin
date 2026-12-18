<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Malleo"></p>

# Malleo for ChatGPT, Codex, Cursor and Gemini CLI

[Malleo](https://getmalleo.com) lets the people who use your web app change it by asking, and shows your team what
they changed. This plugin connects your AI agent to your Malleo workspace, so you can set Malleo up in your app, read
what your dashboard says, turn what your users asked for into work, and change who can ask.

It is one package in the open [Agent Plugins](https://agent-plugins.org) format: a connection to Malleo's MCP server
and four skills written in plain Markdown.

## Add it to your agent

| Agent | How |
|---|---|
| ChatGPT and Codex | Find **Malleo** in the plugin directory once it is listed. Until then, in Codex: `codex plugin marketplace add getmalleo/malleo-plugin`, then add Malleo from the **Malleo** marketplace. |
| Cursor | Find **Malleo** in the marketplace once it is listed, or copy this folder into `~/.cursor/plugins/local/malleo` and reload. |
| Gemini CLI | `gemini extensions install https://github.com/getmalleo/malleo-plugin` |
| Claude Code | Use [Malleo for Claude Code](https://github.com/suhaanm/malleo-claude-plugin), listed in Anthropic's plugin directory. |
| Any other MCP client | Add the server `https://getmalleo.com/mcp` (Streamable HTTP, OAuth). |

The first time the agent uses a Malleo tool, it opens getmalleo.com in your browser: sign in, pick the workspace and
choose what it may do.

## What you can ask

| Skill | What it does |
|---|---|
| setup | Adds Malleo to your app: works out the stack, picks or creates the project, has Malleo run its server with your app's addresses and sign-in, adds Malleo's tag to your pages, connects the databases, code and services you choose (your tracker, your own AI provider keys, people data, webhooks), and checks that the widget loads. |
| insights | Reads your dashboard for a period and reports what matters: the numbers, unusual days, what people asked for, what happened to their changes, who comes back, changes that broke, usage against your plan and what waits for your team, with next steps. |
| requests | Groups what your users asked Malleo for and couldn't get, ranks it by how many people asked, and files the ones you choose in Linear, Jira or GitHub Issues, or builds one in your codebase. |
| who-can-ask | Changes who may ask Malleo and how often, shows how many people would gain or lose access, and saves only when you agree. |

You don't have to name the skills. Ask in your own words ("how did Malleo do this month?", "limit free users to five
changes a day") and the agent picks the right one. It can also use any of Malleo's tools directly.

## Safe by design

- The agent acts as you, in the workspace you pick, with your role. It can't do anything your role can't.
- At sign-in you choose what it may do: see insights and settings (always), set things up, create API keys and
  webhooks, and connect data and services (the last two off unless you tick them). An agent that asks also sees your name and
  email, so it can tell your accounts apart.
- Anything risky (pausing or archiving a project, taking access away, revoking a key, a webhook's new secret,
  disconnecting a database, code host, tracker, AI provider key or people data) shows you a preview first and happens
  only after you say yes.
- Every change is in your workspace's audit log, marked with the agent's name.
- Billing, your team and roles stay in the dashboard.
- End the connection at any time in the Malleo dashboard, under Settings, AI agents.

## AI models behind some answers

Most tools answer straight from your Malleo workspace, with no AI model involved. A few hand part of the work to
another AI model, and say so in their descriptions:

- **AI summary** (`get_ai_summary`): the written summary of a period is written by a Malleo model, an AI model that
  Malleo Cloud runs, from your workspace's figures. The text you read is that model's.
- **Your own AI keys** (`add_ai_key`, `check_ai_key`, `test_ai_model`): adding, checking or testing a key your
  workspace chose sends a short test message to that key's AI provider (such as OpenAI), and Malleo reports whether
  its model answered.

The changes your app's users ask Malleo for are written by Malleo models, or by your workspace's own AI provider if
you chose one. This plugin only reads and reports on them.

## Data it sends

Each tool call goes to Malleo's MCP server, signed in as you, with what the agent passes to that tool: a project, a
period, a rule you asked for, a note, and, only when you ask for them to be connected, a database's address, a code
host's or tracker's token, an AI provider key or a people data service's key. The answers come from your Malleo workspace: figures, settings and what your app's users asked
for. Your users' names and emails stay hidden unless a workspace admin turns them on. Malleo's
[privacy policy](https://getmalleo.com/legal/privacy) covers what Malleo keeps.

## Help

Docs: [getmalleo.com/docs](https://getmalleo.com/docs#mcp). Support: [getmalleo.com/support](https://getmalleo.com/support)
or support@getmalleo.com.

Malleo's MCP server works on every Malleo plan, Free included. Tools a plan doesn't include say which plan unlocks them.

## License

MIT
