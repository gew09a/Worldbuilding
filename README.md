# Worldbuilding

Obsidian vaults used as lorebooks for the [Writing App](https://github.com/gew09a/Writing_App). One folder per world. Each folder is a complete vault.

| Folder | World |
|---|---|
| `Star Wars 1190` | The Star Wars galaxy about 1190 BBY, in the back half of the Legends New Sith Wars. 338 notes: the world, plus a `Story` folder of notes for one particular plot. A personal setting built on Legends, not an attempt at official canon. |

## Get the files

On the GitHub page choose **Code > Download ZIP** and unzip it anywhere, or `git clone` the repository. No account is needed.

## Use a world in the Writing App

1. In the app, create a project and paste the path of the world's folder (for example `...\Worldbuilding\Star Wars 1190`). Use the world's folder, not the top of this repository.
2. Pick or create the note you want to write in.

Nothing else has to be set up. Every note states its own starting lore setting in its front matter:

- `lore: always` is sent with every request (the notes in `00 Always`).
- `lore: keyword` is sent when the note's file name, an alias or a key appears in the recent story.
- `lore: off` is never sent (the notes in `_Meta` and `Story/_Author`).

Changes you make on the app's Lore tab are saved by the app on that computer. They are not stored in these files, so they do not travel with the repository.

To use a world for a different story, set the notes in its `Story` folder to off on the Lore tab, or delete that folder from your copy.

## Open a world in Obsidian

Choose **Open folder as vault** and pick the world's folder.

## Where to start reading

In each world, `_Meta/World Briefing.md` explains the setting and `_Meta/Vault Guide.md` explains how the notes are organized.
