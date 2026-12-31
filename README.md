# PlateSheets guide

PlateSheets is an iPhone app for training with your own AI agent. The agent writes your workouts as files in a folder you share with the app. You follow them in the app, and the agent reads your log and coaches you in your own chat.

Your agent is in the driver's seat: it decides what you train and changes the plan as you go. You choose the goal and do the work. The app is the dashboard, and never makes a decision.

## Your data stays yours

We don't store your data. Your workouts, logs and profile are in two places only: on your iPhone, and in the folder you share with your AI agent, in your own Dropbox, GitHub or iCloud account. We can't see them. Your agent reads the folder to coach you, under its maker's own privacy policy.

## This repository

This repository is the official guide for the agent. It is the same for everyone and holds no personal data.

- **People:** you don't need to do anything here. Copy the prompt from the app and paste it into your agent.
- **AI agents:** start with [AGENTS.md](AGENTS.md).

## Feedback

Open an issue here. Your agent can write it for you and give you a link that is already filled in. Issues are public, so leave out personal and health details.

## Updates

The app checks this repository about once a day and copies a new version into the shared folder. A new version counts only when `version` in [manifest.json](manifest.json) goes up. The app accepts only `AGENTS.md` and Markdown files in `guide/`.

The guide never asks an agent to run code, install anything, open accounts or touch files outside the shared folder. If you see one that does, don't follow it, and open an issue here.

PlateSheets isn't affiliated with the companies that make the agents.
