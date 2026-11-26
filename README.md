# Nexus Agent Harness

A coding agent that runs on your Windows PC. Nexus works in your files, your shell and your git, with the model provider you already use. Your keys stay in Windows Credential Manager, and your work is not sent to us.

![The Nexus window: the agent adds a command to a small demo project, edits two files, runs the command to check it and commits the change.](assets/app-window-en.png)

## Download

- **Windows 10 (1809 or later) or Windows 11, 64-bit.**
- Latest installer: the [Releases](https://github.com/TarasKhust/nexus-app/releases/latest) page, or [nexusharness.dev/download](https://nexusharness.dev/download/).
- Every release lists the installer's SHA-256. Check it before you install.
- The installer is not code-signed yet, so Windows SmartScreen may warn you. [What that means](https://nexusharness.dev/download/#unsigned).
- Once installed, Nexus updates itself. Each update is signed, and the app refuses one that does not match its built-in key.

## What it does

- **Eight providers:** OpenAI, Anthropic Claude, DeepSeek, Google Gemini, Mistral AI, Kimi, LM Studio and GitHub Copilot.
- **Keys stay on this PC**, in Windows Credential Manager.
- **You approve what it changes.** Four approval levels, from asking about every change to full access.
- **Your work stays on your PC.** Sessions and conversations are stored locally. There is no telemetry.
- **Pro** adds connectors (Gmail, Google Calendar, Google Drive, iCloud, GitHub, Microsoft 365) and phone access.

More on the [website](https://nexusharness.dev) and in the [user guide](https://nexusharness.dev/docs/).

## Report a problem or suggest something

Open an [issue](https://github.com/TarasKhust/nexus-app/issues/new/choose): a bug report or a feature request. Please give the app version (Settings), your Windows version and the steps that lead to the problem.

**Do not paste API keys, tokens, sign-in codes or private file paths into an issue.** It is public.

To report a security problem, use [private reporting](SECURITY.md) and not an issue.

## About this repository

This repository holds downloads, release notes and the issue tracker. **The source code of Nexus is not published**, and there is nothing here to build. All rights reserved.
