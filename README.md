<p align="center">
  <img src="assets/banner.png" alt="MCP Server for AI Agents for Odoo" width="100%">
</p>

<h1 align="center">MCP Server for AI Agents</h1>

<p align="center">
  Connect Claude, ChatGPT, Cursor and other AI assistants to Odoo, with confirm-before-delete, field and record rules, and multi-database support.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Odoo-16.0%20%7C%2017.0%20%7C%2018.0%20%7C%2019.0%20%7C%2020.0-714B67" alt="Odoo 16.0 | 17.0 | 18.0 | 19.0 | 20.0">
  <img src="https://img.shields.io/badge/License-OPL--1-0A1628" alt="License OPL-1">
  <img src="https://img.shields.io/badge/Price-from%20%24200%20USD-FF6B2B" alt="From $200 USD">
</p>

<p align="center">
  <a href="https://apps.odoo.com/apps/modules/19.0/th_mcp_server">
    <b>⬇&nbsp;&nbsp;Get it on Odoo Apps</b>
  </a>
  <br>
  <a href="https://apps.odoo.com/apps/modules/19.0/th_mcp_server_pro">Pro</a> · <a href="https://apps.odoo.com/apps/modules/19.0/th_mcp_server_premium">Premium</a>
</p>

---

## Overview

Let AI assistants work in your Odoo, on your terms. Claude, ChatGPT, Cursor, VS Code, Gemini and Codex can search, report on and update Odoo through the Model Context Protocol (MCP). You decide what they see, what they change, and when they have to ask first.

Each database gets its own Connection URL, `https://<your-odoo>/mcp/<database>`. A setup wizard opens after install and gets your first assistant connected in about five minutes.

<p align="center">
  <img src="assets/setup.gif" alt="The setup wizard from start to finish, then copying the Connection URL" width="90%">
</p>

## Features

- ✋ **Asks before it acts**: deletes, bulk changes and outgoing emails wait for your yes, in chat or in Odoo.
- 🧪 **Dry run**: see what a change would do before it happens.
- 🔢 **Write limits**: cap how many records one AI call can touch, model by model.
- 🙈 **Hidden fields, filtered records**: salaries, cost prices or another company's data never reach the AI.
- 🔑 **Rules per key**: the sales team's key can see less than the admin's.
- 📜 **A full trail**: every call is logged, and everything the AI posts in chatter carries an AI badge.
- ⚡ **Connected in five minutes**: a setup wizard, ready-to-copy setup for Claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, VS Code, Gemini CLI and Codex, and a **Test connection** that tells you exactly what to fix.
- 🔐 **Two ways to sign in**: browser assistants sign in with Odoo (OAuth). Developer tools use MCP keys with expiry, rotation and IP limits.
- 🏢 **Works on every Odoo setup**: one Connection URL per database, multi-company aware, and servers hosting several databases work without a dbfilter.
- 🛠️ **Your own tools, no code needed**: build lookups, actions and button calls from Odoo's own filter and server-action editors, with six ready-made templates. Report PDFs, CSV/XLSX exports and reusable prompts too.

## Screenshots

### The Overview

The Connection URL, the setup checklist, **Test connection** all green, and ready-to-copy setup per client.

<p align="center">
  <img src="assets/overview_screenshot.png" alt="The MCP Server Overview: the Connection URL, the setup checklist, Test connection all green and the Claude.ai tab" width="90%">
</p>

### Pick what the AI can use

The setup wizard's presets: Sales, CRM, Inventory, Accounting.

<p align="center">
  <img src="assets/wizard.png" alt="The setup wizard's preset step, with Sales and CRM ticked" width="90%">
</p>

### You decide what the AI sees

An access rule per model, with hidden fields, record filters and write limits, and **Preview as key** to check the result.

<p align="center">
  <img src="assets/access.png" alt="A Sales Order access rule with margin hidden, and Preview as key for the Sales team key" width="90%">
</p>

### Every call on record

The Activity log, with outcomes such as Dry run, Confirmed, Blocked by limit and Blocked by rule.

<p align="center">
  <img src="assets/activity.png" alt="The Activity log, with outcomes such as Dry run, Confirmed, Blocked by limit and Blocked by rule" width="90%">
</p>

### Your own tools, no code

A Lookup tool built from Odoo's filter editor, with its parameter rows.

<p align="center">
  <img src="assets/custom_tool.png" alt="A Lookup tool with its filter and parameter rows" width="90%">
</p>

### See exactly what each key can do

The Playground, running a create as a dry run for the Sales team key.

<p align="center">
  <img src="assets/playground.png" alt="The Playground, running a create as a dry run for the Sales team key" width="90%">
</p>

## Comparison

|                                        | Typical free MCP app | MCP Server for AI Agents |
| -------------------------------------- | :------------------: | :----------------------: |
| Native MCP endpoint                    |          ✓           |            ✓             |
| Confirm, dry-run, write limits         |          –           |            ✓             |
| Hidden fields & record rules per key   |          –           |            ✓             |
| Multi-database without dbfilter        |          –           |            ✓             |
| Setup wizard & connection test         |          –           |            ✓             |
| No-code custom tools                   |          –           |            ✓             |
| Setup help and user training           |          –           |     Pro & Premium        |

## What it doesn't do

- It doesn't run on Odoo Online (SaaS). You need Odoo.sh or your own server.
- It doesn't undo AI changes. Dry run and confirmation stop mistakes before they happen.
- It isn't a chat window inside Odoo. You keep using your own AI assistant.
- Servers with several databases need one line added to the Odoo config. With Pro, we add it with you. With Premium, we add it for you.

## Your data

Only the fields and records your access rules allow are sent, and only to the AI assistant your user connects (for example Anthropic's Claude or OpenAI's ChatGPT). Nothing is sent until an admin turns on MCP access and a user connects a client. **TechHive receives no data.**

## Documentation

- [Setup guide](docs/setup-guide.md): install, run the wizard, and connect your first AI assistant.
- [Admin guide](docs/admin-guide.md): access rules, confirmations, custom tools, the Playground and the Activity log.
- [Security & privacy](docs/security-and-privacy.md): what is sent, to whom, and how access is enforced.
- [Changelog](docs/CHANGELOG.md)

## Not just a plugin

Take the plugin on its own, or let us set it up and help your team use it well.

|                  | **Basic**                    | **Pro** ⭐                                           | **Premium**                                             |
| ---------------- | :--------------------------: | :-------------------------------------------------: | :-----------------------------------------------------: |
| **Price**        | **$200**                     | **$500**                                            | **$790**                                                |
| What you get     | The plugin from Odoo Apps    | The $200 plugin plus $300 of setup and training     | Pro, plus $290 of deployment, support and coaching      |
| Every feature    | ✓                            | ✓                                                   | ✓                                                       |
| Setup            | You use the setup wizard     | We install and connect it with you on a call        | We deploy it on your server or Odoo.sh for you          |
| User training    | –                            | ✓                                                   | ✓                                                       |
| Support          | –                            | –                                                   | 10 hours, used within 90 days                           |
| Prompt coaching  | –                            | –                                                   | ✓                                                       |
| Prompt review after a month | –                 | –                                                   | ✓                                                       |
| **Get it**       | [MCP Server for AI Agents](https://apps.odoo.com/apps/modules/19.0/th_mcp_server) | [MCP for AI Agents Pro](https://apps.odoo.com/apps/modules/19.0/th_mcp_server_pro) | [MCP for AI Agents Premium](https://apps.odoo.com/apps/modules/19.0/th_mcp_server_premium) |

Each Package is its own listing on Odoo Apps, and Pro and Premium install the plugin with them. After you buy Pro or Premium, we email you within one working day to book a session.

**Support hours.** Premium includes 10 hours for setup questions, access rules and custom tools, used within 90 days of your purchase. After that, our rate is $29/hour.

**Prompt coaching.** Most people who use an ERP are not prompt engineers. The data is already in Odoo, it just needs the right question. We guide your users so they get better results.

**Prompt review.** A month later, we go over the prompts with your users and revise them where needed.

## How it works

1. **Buy** *(all packages)*: buy your Package on Odoo Apps. For Pro and Premium, we email you within one working day to book a session.
2. **Set up** *(all packages)*: install the module and connect your AI assistant with the setup wizard. With Pro, we do it with you. With Premium, we deploy it for you.
3. **Train** *(Pro & Premium)*: we train your users to work in Odoo through their AI assistant, within the access rules you set.
4. **Support** *(Premium)*: ten hours of support for setup questions, access rules and custom tools, used within 90 days. After that, our rate is $29/hour.
5. **Coach** *(Premium)*: we help your users ask the right questions, so they get better answers from the data already in Odoo.
6. **Review** *(Premium)*: a month later, we go over the prompts with your users and revise them where needed.

## Versions

|                   |                                                                                |
| ----------------- | ------------------------------------------------------------------------------ |
| **Price**         | Basic $200 · Pro $500 · Premium $790 (USD, on Odoo Apps)                       |
| **Odoo versions** | 16.0 · 17.0 · 18.0 · 19.0 · 20.0                                               |
| **License**       | OPL-1                                                                          |
| **Covers**        | All your own databases on one Odoo version: production, staging and test       |
| **Get it**        | [Odoo Apps listing](https://apps.odoo.com/apps/modules/19.0/th_mcp_server)     |

## Support

Built by **TechHive Solutions**, a certified Odoo Partner and official Anthropic Claude Partner. We build AI integrations, ERP setups, custom Odoo plugins, and enterprise apps.

Questions about a Package? Email us. Custom tools, integrations and configuration beyond the packages cost $29/hour. Want to see it first? Book a 15-minute demo by email.

- 🌐 [techhivesolutions.com](https://techhivesolutions.com)
- ✉️ [info@techhivesolutions.com](mailto:info@techhivesolutions.com)

## License

The module is distributed under **OPL-1** via [Odoo Apps](https://apps.odoo.com/apps/modules/19.0/th_mcp_server). Content in this repository © TechHive Solutions. Source code is not included here.
