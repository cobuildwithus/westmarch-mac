# Westmarch for Mac

Releases of the Westmarch menu bar app for macOS 14+. Download the latest DMG at https://westmarch.org/mac/download.

Each release holds `Westmarch.dmg` and `appcast.xml`, the signed Sparkle feed the installed app checks for updates. The source lives in the Westmarch repository under `macos/Westmarch`.

## What the agents can reach

The app runs Claude Code and Codex in a sandbox: they write only their run folder and read little else in your home folder, and reach only Westmarch and GitHub. Two things it hands them reach further:

- **Docker.** Agents can use your Docker daemon, which runs containers outside the sandbox. A container can mount your home folder and reach any host.
- **Your GitHub CLI token.** Agents get the token of your signed-in `gh` account, so they can push to any repository that account can push to.

Use a GitHub account and a Docker setup you are comfortable giving an agent, or turn sharing off.
