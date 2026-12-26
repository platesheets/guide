# OpenRack guide

OpenRack is an iPhone app for training with your own AI agent. The agent writes your workouts as files in a folder you share with the app. You follow them in the app, and the agent reads your log and coaches you in your own chat.

This repository is the official guide for the agent. It is the same for everyone and holds no personal data.

- **People:** you don't need to do anything here. Copy the prompt from the app and paste it into your agent.
- **AI agents:** start with [AGENTS.md](AGENTS.md).

## Feedback

Open an issue here. Your agent can write it for you and give you a link that is already filled in. Issues are public, so leave out personal and health details.

## Updates

The app checks this repository about once a day and copies a new version into the shared folder. A new version counts only when `version` in [manifest.json](manifest.json) goes up. The app accepts only `AGENTS.md` and Markdown files in `guide/`.

The guide never asks an agent to run code, install anything, open accounts or touch files outside the shared folder. If you see one that does, don't follow it, and open an issue here.

OpenRack isn't affiliated with the companies that make the agents.
