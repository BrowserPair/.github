<p align="center"><img src="https://browserpair.com/mark.svg" width="72" alt="BrowserPair logo"></p>

# BrowserPair

**Your AI agent. Your browser. Your rules.**

Connect ChatGPT, Claude, or your own AI agent to the Chrome profile you already use. BrowserPair combines scoped browser access, human approvals, durable tasks and verified outcomes through Remote MCP and REST.

[Website](https://browserpair.com) · [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac5859a310c8191b959b4cfd69b2668) · [Start free](https://app.browserpair.com/) · [Documentation](https://docs.browserpair.com/) · [Chrome extension](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof)

## Start here

| Resource | What you will find |
| --- | --- |
| [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac5859a310c8191b959b4cfd69b2668) | Connect BrowserPair in ChatGPT through its published plugin and OAuth |
| [Product hub](https://github.com/BrowserPair/browserpair) | Setup, use cases, product questions and community |
| [Documentation](https://docs.browserpair.com/) | Quickstart, permissions, MCP and REST reference |
| [Examples](https://github.com/BrowserPair/examples) | Small REST examples and MCP connection recipes |
| [Integrations](https://github.com/BrowserPair/browserpair-integrations) | Official MCP client and editor integration packages |
| [Skills](https://github.com/BrowserPair/skills) | Reusable workflows with clear inputs, boundaries and verification |
| [Awesome browser agents](https://github.com/BrowserPair/awesome-browser-agents) | A curated browser-agent ecosystem guide, including alternatives |

Check the [Chrome Web Store listing](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof) for the currently published extension version.

## How it works

1. Pair your Chrome profile with BrowserPair.
2. Choose the browser, task intent and Standard or Developer mode.
3. For ChatGPT, [open the published BrowserPair plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac5859a310c8191b959b4cfd69b2668) and choose **Connect**. For Claude or other supported agents, use MCP/REST; you can also configure your own model in the app.
4. Review approvals when needed and verify the result on the page.

Signed-in sessions stay in your Chrome profile. Task observations may reach your connected model; see [Security](https://browserpair.com/security) and [Privacy](https://browserpair.com/privacy).

This organization hosts public documentation and community resources. The BrowserPair application source is maintained separately and is private.

[Changelog](https://browserpair.com/changelog/) · [Status](https://status.browserpair.com/) · [Support](https://browserpair.com/support)

## Plans

Free includes 100 task credits per UTC calendar month, one connected browser and two active agent keys. Pro is €5 per month, with 2,000 credits per paid billing period, up to five browsers and ten active agent keys. Active Pro accounts can buy 1,000 additional non-expiring credits for €3. Monthly credits do not roll over. One accepted browser task uses one credit; browser time, screenshots and individual MCP/REST actions are not billed separately by BrowserPair. A user's AI provider may charge separately. An identical idempotent retry does not create or charge a second task. Check [current pricing](https://browserpair.com/pricing/) and your account's usage for exact limits and reset time.

BrowserPair normally works in its task tabs in the background so you can continue using Chrome. A task may need you to grant site access, approve an operation or enter information yourself. Keep the paired browser online; do not assume every page works unattended.

Call `tools/list` first. OAuth-connected clients use named action tools; agent-key MCP clients use `task_respond` with an action object. ChatGPT's published plugin exposes a narrower surface (no WebMCP pass-through or batch tool); do not assume another client's tools are available. Never invent tools, refs or interaction generations.

## Permission modes

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks only before payments and purchases, sign-in, account or security changes, deleting, sending or publishing, and passwords or secrets. File uploads and downloads are enabled by default in both modes and can be disabled separately in account Permissions. Developer has no mode confirmations. Task-requested confirmations and Chrome site permissions still apply; Chrome may ask you to grant site access.

Sign in with Google, GitHub or email/password. Remote MCP: `https://mcp.browserpair.com`; REST: `https://api.browserpair.com`.

Agents can observe bounded full-document interactive references and search captured full-page text; unloaded or virtualized content may be absent. Outcomes are reported as verified only when supported by page evidence. Uncertain steps are never repeated automatically.

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
