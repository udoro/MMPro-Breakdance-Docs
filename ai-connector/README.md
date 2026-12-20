---
icon: sparkles
---

# AI Connector

The AI Connector lets an AI agent build and edit your Mega Menu Pro header in Breakdance. You describe what you want in plain English, and the agent builds it with the DWC elements, the same ones you use in the builder.

***

## What you need

* **Mega Menu Pro + Header Builder for Breakdance**, installed, with your license key active. See [Installation](../getting-started.md).
* **A Breakdance MCP server on your site.** It gives the agent tools such as `get-post-tree` and `edit-post`.
* An **AI agent that can use MCP tools**, such as [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), [Codex](https://openai.com/codex/) or [Cursor](https://www.cursor.com).

A chat window with no tools won't work.

***

## Set it up

Connect your agent to your site. With Mega Menu Pro 1.1.0 or newer, that's all: the skills come with the plugin.

### Step 1: Connect your agent to your Breakdance site

Follow Breakdance's own guide: [Connect Your AI Agent](https://breakdance.com/documentation/getting-started/connect-your-ai-agent/). In short:

1. In WordPress, go to **Breakdance > Settings > Agents & MCP**. Install or activate **Agent Connector**.
2. Click **Connect**, pick your agent in the wizard, and follow its steps.
3. If your agent can't reach Breakdance, go back to **Breakdance > Settings > Agents & MCP**. Turn on **Enable MCP Access**, and click **Save Changes**.

Start a new session when you're done, because agents only load MCP servers when a session starts.

To check it worked, ask the agent: "List the Breakdance element slugs that start with DWCMegaMenuPro." You should see `DWCMegaMenuPro\DWCHeader`, `DWCMegaMenuPro\DWCNav` and the other DWC elements. If you don't, check that your license key is active in **Settings > Mega Menu Pro**.

### Step 2: Nothing to download

The skills teach your agent how the DWC elements fit together and which settings they have. Mega Menu Pro 1.1.0 and newer has them built in. Your agent gets them from your site, so just ask for what you want, for example "Build a nav with Mega Menu Pro".

They update with the plugin, so there's nothing to keep up to date.

**On an older version, or want the skills as files?** Make a folder for this work on your computer, open it in your agent, and paste this into the chat:

```
Use curl to download these three files into a folder called mmpro-breakdance-skills in this project. Then read mmpro-breakdance-skills/mmpro-breakdance-skills.md and follow it.
https://raw.githubusercontent.com/udoro/MMPro-Breakdance-Docs/main/ai-connector/mmpro-breakdance-skills/mmpro-breakdance-skills.md
https://raw.githubusercontent.com/udoro/MMPro-Breakdance-Docs/main/ai-connector/mmpro-breakdance-skills/mmpro-breakdance-skills-build.md
https://raw.githubusercontent.com/udoro/MMPro-Breakdance-Docs/main/ai-connector/mmpro-breakdance-skills/mmpro-breakdance-skills-reference.md
```

**Prefer a manual download?** [Download this repository](https://github.com/udoro/MMPro-Breakdance-Docs/archive/refs/heads/main.zip), copy the `ai-connector/mmpro-breakdance-skills` folder into your project folder, and tell your agent to read `mmpro-breakdance-skills/mmpro-breakdance-skills.md`.

***

## What you can ask for

**Build**

> *"Build me a header with my logo, Home, a Services dropdown with Design and Hosting, a Products mega menu with two columns of links, and Contact."*

> *"Add a Shop mega menu with tabs for Phones, Laptops and Audio."*

**Change**

> *"Make the header sticky, and hide the top bar when I scroll down."*

> *"Make the Products mega menu full width, with the content 1200px wide in the middle."*

> *"Open the mobile menu from the left, and make submenus open in place."*

The agent works on the header you name. If your site has more than one header, it asks which one.

***

## Check the result

The agent checks the structure it built, but it can't hover menus or open the mobile menu. After a change, open your site and check:

* the dropdowns and mega menus on hover
* the mobile menu on a phone
* the sticky header, if you changed it
