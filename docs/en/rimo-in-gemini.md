# Rimo in Gemini

[English](../en/rimo-in-gemini.md) | [日本語](../ja/rimo-in-gemini.md)

Connect Rimo to **Gemini** and ask about your meeting notes right inside a Gemini chat. Gemini looks things up in Rimo and answers:

- *"Show me my Rimo notes from last week."*
- *"Summarise last week's client meeting from Rimo."*

There is **nothing to install**. You add one link in Gemini's settings, sign in with your usual Rimo account in your browser, and you're done.

**The link to add:**

```
https://mcp.rimo.app/mcp
```

Rimo goes in as a **custom app** — Google's term for an MCP server you add yourself. You add it under **Customize → Connectors** and then use it in an ordinary Gemini chat.

> Using Claude, ChatGPT, or Microsoft Copilot instead? See [Rimo in Claude](rimo-in-claude.md), [Rimo in ChatGPT](rimo-in-chatgpt.md), or [Rimo in Microsoft Copilot](rimo-in-microsoft.md). On your own machine with a coding tool (Claude Code, Cursor, Codex)? See [Rimo in Coding Tools](setup-guide.md).

---

## Before you start

- A **Rimo account** — the same one you normally sign in with, in a team / organization.
- A **Google AI Pro** or **Google AI Ultra** plan. Your plan shows next to your name at the bottom of the Gemini sidebar.
- **A computer.** You add a custom app from Gemini on the web. Once it's connected it works in the Gemini mobile app too.

Custom apps are still rolling out, so what you see can differ by account and region — Google lists the current conditions on [its own help page](https://support.google.com/gemini/answer/17209137). If the **Custom** button isn't there, that's why.

You never type a Rimo password or key into Gemini. You sign in on Rimo's own page, in your browser.

---

## Add Rimo as a custom app

1. Open [gemini.google.com](https://gemini.google.com) on your computer and click **Customize** in the sidebar.
2. Open the **Connectors** tab and click **+ Custom**.

   ![The Gemini sidebar with Customize selected, the Connectors tab open, and the + Custom button](../images/assets/gemini-connectors.png)

3. The **Connect to an MCP server** dialog opens. Paste the Rimo MCP server URL into **MCP Server URL**, leave **Additional settings** alone, and click **Next**.

   ```
   https://mcp.rimo.app/mcp
   ```

   ![The Connect to an MCP server dialog with the Rimo MCP server URL pasted in and the Next button](../images/assets/gemini-add-custom-app-link.png)

4. In **Connect this MCP server**, scroll down, tick **I understand and accept the security and privacy risks of connecting this custom app**, and click **Connect**.

   ![The Connect this MCP server dialog scrolled to the risk checkbox and the Connect button](../images/assets/gemini-accept-risks.png)

5. On **Link your Google Account and [Custom] Rimo account**, scroll down and click **Agree and continue**.

   ![The Link your Google Account and [Custom] Rimo account dialog with the Agree and continue button](../images/assets/gemini-link-account.png)

---

## Sign in to Rimo

Gemini sends you to Rimo's own page, headed **Do you allow access to Google?**

1. Under **Account to grant access**, pick the account whose notes Gemini may look at.
2. Click **Allow access**. (**Deny** cancels.)

   ![Rimo's Do you allow access to Google? page with the Account to grant access dropdown and the Allow access button](../images/assets/gemini-rimo-allow-access.png)

3. Back in Gemini, **Save your custom app** appears. The name is filled in as **Rimo**, with the Rimo logo — change the name if you like — and **Available actions** lists the Rimo tools Gemini found. Click **Connect**.

   ![The Save your custom app dialog showing the Rimo logo, the name Rimo, and the list of available actions](../images/assets/gemini-save-custom-app.png)

Rimo now sits under **Custom apps** at the bottom of the **Connectors** tab. Its handle is **@Rimo**.

![Rimo listed under Custom apps on the Connectors tab](../images/assets/gemini-app-connected.png)

> You won't need to do this again unless you disconnect or delete the app.

---

## Use it in a chat

1. Start a **New chat**, type `@`, and choose **Rimo** under **Connectors**. (Or click **⋯** next to Rimo under **Custom apps** and choose **Use now**.)

   ![The @ menu in a new Gemini chat with Rimo marked under Connectors](../images/assets/gemini-at-mention.png)

2. Ask in plain language after it. Gemini often reaches for Rimo on its own when you mention your Rimo notes, but choosing **@Rimo** makes sure it does.

3. Gemini looks it up in Rimo and answers, e.g. *"Show me my Rimo notes from last week."*

   ![Gemini answering Show me my Rimo notes from last week with a table of notes showing date, title, duration, type, and status](../images/assets/gemini-chat-answer.png)

---

## Example things to ask

- "Show me my Rimo notes from this week."
- "Which Rimo meetings did I attend last sprint?"
- "Get the transcript of my last Rimo meeting."
- "Who was in that meeting?"
- "Find my Rimo notes about pricing strategy."
- "Find my notes about onboarding — even the ones that don't use that exact word."
- "Looking at my Rimo notes, what did we decide about the Q3 release?"

Rimo only ever shows Gemini what **you** can see in Rimo.

---

## Switching accounts & turning it off

Click **Rimo** under **Custom apps** to open its page, which has **Disconnect** and a **⋯** menu.

![The Rimo page with its @Rimo handle, the Disconnect button, and the ⋯ menu marked](../images/assets/gemini-app-details.png)

- **One account at a time.** A connection looks at the single account you picked on the **Do you allow access to Google?** page. To use a different one, delete the app and add it again, choosing the other account.
- **Disconnect.** Click **Disconnect**. Gemini stops using Rimo, but the app stays under **Custom apps**, so you can connect and sign in again later.
- **Delete it.** Open **⋯**, choose **Delete**, and confirm. This removes the server from Gemini and unlinks it from your Google Account. You can add it again with the same link at any time.

---

## If something doesn't work

**There's no Custom button.** Check that you're on the **Connectors** tab of **Customize**. Custom apps need a **Google AI Pro** or **Ultra** plan and are still rolling out — see [Before you start](#before-you-start).

**Gemini never uses Rimo.** Make sure Rimo is listed under **Custom apps** and is connected, then choose **@Rimo** in your prompt. Without it, Gemini may reach for a different app instead.

**Gemini can't find a note you know exists.** It only sees what your own account can see, in the one account you granted access to. If the note belongs to a different organization, delete the app, add it again, and pick that one on the **Do you allow access to Google?** page. A note a colleague never shared with you won't show up.

**Rimo's tools look out of date.** Delete the app and add it again to get a fresh tool list.

**It worked before and now it doesn't.** Click **Rimo** under **Custom apps**: if it shows as disconnected, connect and sign in again. If that doesn't help, delete the app and add it again.

---

## Official Gemini help

- [Connect & manage custom apps for Gemini Apps](https://support.google.com/gemini/answer/17209137)

---

## See also

- [Rimo in Claude](rimo-in-claude.md) — the same thing for Claude
- [Rimo in ChatGPT](rimo-in-chatgpt.md) — the same thing for ChatGPT
- [Rimo in Microsoft Copilot](rimo-in-microsoft.md) — connect through a Copilot Studio agent using DCR
- [What you can do with MCP](mcp.md) — the tools and example prompts, the same for every client
- [Authentication](authentication.md) — how Rimo sign-in and accounts work
