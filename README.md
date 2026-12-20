# Synapse Memory for Windows

**What if your AI remembered where you left off?**

You spent Friday debugging. On Monday, you open a fresh chat and skip the recap.

> What finally worked, and what should we test next?

**Synapse Memory** gives your AI tools a shared, searchable memory on your PC. Your connected assistant can save decisions, results and next steps automatically. Come back hours, days or years later, in the same chat or a new one, and pick up from your last saved checkpoint. You can even switch AI tools.

**[Download free for Windows x64](https://www.businessedgeanalytics.com/synapse-memory/#download)** · [Try the interactive demo](https://www.businessedgeanalytics.com/synapse-memory/) · [Latest release and checksums](https://github.com/seek4coherence/synapse-memory-releases/releases/latest)

Free for personal use with **50 active memories** shared across all projects in one database. No time limit.

## One project, more than one AI

**Friday in Cursor** · Your voice agent finally responds faster, but it still talks over you. You've already figured out why. Canceling the model request leaves audio in the playback queue.

**Monday in Codex** · Your agent recalls the checkpoint and suggests a test. Interrupt the first sentence. Does the second still play? You can work on the queue without spending another morning tuning the model.

[![Voice agent demo showing Claude Code, Codex, OpenRouter through an MCP client and Cursor sharing a checkpoint stored on your PC](images/shared-memory.png)](https://www.businessedgeanalytics.com/synapse-memory/#setup)

Connect **Cursor, Codex, Claude Code, Gemini CLI, Cline** or **GitHub Copilot in VS Code** to the same database and project. Other apps can connect if they support local Model Context Protocol (MCP) servers over stdio. Use OpenRouter through a compatible client such as Cline.

## What would you want your AI to remember?

| If you use AI for… | Try asking… | What your AI can recall |
| --- | --- | --- |
| Software development | “Why did we pin that dependency?” | The failing test, the version that passed and the reason you kept it. |
| AI engineering | “Which change stopped the agent from calling the same tool twice?” | Past experiments, their outcomes and patterns across runs. |
| Planning your day | “My meeting moved. What can I still finish before pickup?” | Open tasks, deadlines and your preference for focused work before lunch. |

[![Personal assistant demo showing a Friday checkpoint in Cursor and a revised Monday plan in Gemini CLI that leaves time for school pickup](images/personal-assistant.png)](https://www.businessedgeanalytics.com/synapse-memory/)

[Try both examples in the interactive demo](https://www.businessedgeanalytics.com/synapse-memory/) and switch tools to see what carries over.

## You decide what stays

- **Keep projects separate.** Your planner remembers pickup time. Your coding project remembers which tests passed. A global preference like “keep answers short” can apply to both.
- **Find a fix in your own words.** Ask about “the speech delay” even if the original note called it “time to first word.” Synapse searches by meaning on your PC.
- **Explore and edit your memories.** Open Memory Explorer to browse the list, see connections in the graph, correct a detail or delete an outdated memory.
- **Take your work with you.** Back up your local database, move it to a new PC or export records from a copy using SQLite.

Storage and search run locally. Your AI app may send retrieved information to its provider. Review its settings before saving sensitive details.

## Get started on Windows

1. Read the [software license and liability disclaimer](TERMS.txt) and [privacy notice](PRIVACY.txt). By downloading, installing or using Synapse Memory you agree to the terms. If you disagree, do not download or use it.
2. [Download the Windows x64 installer](https://www.businessedgeanalytics.com/synapse-memory/#download). It includes Python and the local search model. Alternatively, follow the [manual ZIP guide](WINDOWS_RELEASE.md) with 64-bit CPython 3.12 and PowerShell.
3. Check the [SHA-256 checksum](https://github.com/seek4coherence/synapse-memory-releases/releases/latest) and confirm the installer publisher is **Business Edge Analytics LLC**. Windows may show a SmartScreen warning for a new build. If in doubt, stop and contact support.
4. Open Synapse Memory and select **Copy MCP command** or **Copy MCP JSON**. Add the server to your AI app and allow it to use the memory tools. For a manual installation, follow the included Windows guide.
5. **Try a fresh chat.** Tell your assistant “Remember that this project uses pytest.” Once it appears in Memory Explorer, open a new chat in the same project and ask which test runner to use.

## Need more than 50 memories?

**[Unlock Unlimited for US $30 once](https://beanalytics.gumroad.com/l/hgstin)** for the current version. No subscription. Activate online in Memory Explorer to lift the limit and keep your existing memories. Your activation then works offline.

Try the free edition before purchasing. See the [terms and refund policy](TERMS.txt). Future updates are not guaranteed.

---

**Business Edge Analytics LLC** · [Product page](https://www.businessedgeanalytics.com/synapse-memory/) · [Support and commercial inquiries](mailto:support@businessedgeanalytics.com)

This repository hosts official downloads and documentation. Synapse Memory is proprietary and licensed for personal use. For commercial use or written permissions, contact us before purchasing. Back up your data before updates. Never send your license key or database to support.

[Provider icon credits and license](images/ICON-LICENSE.txt)
