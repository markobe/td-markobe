# td-markobe

A small 3D tower defense game, in testing. Free, without ads or accounts.

## Play in the browser

[Open the game](https://td-markobe.markobe-td.workers.dev) on a phone, tablet or computer. There is nothing to install.

## Install on Android

**With [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest)**, a free app that gets every new version for you:

1. Install Obtainium.
2. On your phone, tap [Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/markobe/td-markobe). Or tap "Add app" in Obtainium and paste `https://github.com/markobe/td-markobe`.
3. Tap "Add", then "Install".

**Without it**: open the [newest version](https://github.com/markobe/td-markobe/releases/latest) on your phone and tap the file that ends in `.apk`. Do the same again for each update.

Android asks once whether it may install apps from there.

## Make maps with an AI agent

Tell your agent something like "make me a map with two roads and a dragon at the end". It needs our skill: `td-markobe-maps-….zip` from the [newest version](https://github.com/markobe/td-markobe/releases/latest).

- **Claude app or claude.ai**: upload the zip as a skill, as [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows. Code execution must be on, so that Claude can check the map.
- **Claude Code**: unpack the zip into `~/.claude/skills/`.
- **Other agents**: unpack it where your agent looks for skills, or give it the folder and ask it to read `SKILL.md`.

Then open the map in the game: tap "Make", then "Open a map file" or "Paste a map".

## Play together

Everyone needs a version with the same middle number, such as 0.5.310 and 0.5.324. If yours don't fit, the game says who must update. The version is behind the gear on the start screen, and the web version is always the newest.
