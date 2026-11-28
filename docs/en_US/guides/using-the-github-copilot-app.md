---
lang: en_US
title: "Getting started with the GitHub Copilot app"
description: Set up the GitHub Copilot app and make your first code change with an agent session.
permalink: /using-the-github-copilot-app
---

The GitHub Copilot app lets you work with an AI agent across a repository or local folder. You can ask questions, review code, and request changes from a session.

## What you need

- A GitHub account and an active Copilot plan, or credentials for a model provider supported by the app.
- Git installed on your computer.
- For Copilot Business or Enterprise, your organization or enterprise must allow the GitHub Copilot app. This setting is separate from the Copilot CLI policy.

## Install and sign in

1. Download the GitHub Copilot app for your operating system from the [download page](https://github.com/features/ai/github-app).
2. Open the app and choose **Sign in to GitHub**, then follow the authentication prompts.
3. If you do not have a Copilot plan, choose whether to sign up or configure a supported model provider.
4. Choose a theme and finish onboarding. You can connect a repository now or add one later.

## Connect a repository or folder

To let a session read and edit code, connect a local folder or repository first. In the sidebar, click the **+** button next to **Sessions**, then choose an option:

- **Open local folder** to use a folder already on your computer.
- **Add GitHub repository** to find and clone a repository from GitHub.
- **Clone repository** to clone from a Git URL, including repositories hosted outside GitHub.

## Make your first change

1. Click the **+** button next to **Sessions**, then select a connected repository or folder.
2. Choose a session mode, such as **Interactive**, below the prompt box.
3. Describe a small change. For example: `Suggest a small low-risk code change in this repository, implement it, and explain the diff.`
4. Review the agent's proposed changes using **Changes**. Respond to requests for input and iterate if needed.
5. If you want to share the change, choose **Create PR** to open a pull request for review.

## Find your way around

The sidebar provides access to sessions, chats, pull requests, issues, automations, search, projects, and customization options. Use **Sessions** for work tied to a repository or local folder; use **Chats** for conversations that do not need a dedicated workspace.

For more information, see the [official GitHub Copilot app quickstart](https://docs.github.com/en/copilot/get-started/quickstart-copilot-app).
