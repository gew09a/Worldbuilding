---
lore: off
basis: extrapolated
---
# Vault Guide

How this vault is set up for the Writing App.

**The present.** Every note is written as of roughly 1190 BBY, forty years after Belia Darzu's death. Notes describe the present and the past only. Nothing later than the present appears anywhere in the lore notes.

**Dates.** Lore notes never say "BBY"; they count in years ago, so the model does not put out-of-world dating into prose. If you move the present, the "years ago" figures need the same shift. The Timeline note has every date in both forms.

**Always-on notes.** The seven notes in `00 Always` carry `lore: always`. Together they cost about 750 tokens. Five describe the setting; `Jedi Character` and `Sith Character` say how those people behave and speak. Everything else is `lore: keyword`.

**Sensory detail.** Notes on things that appear in scenes (lightsaber, armor, blaster, droid, technobeast and so on) have a second paragraph saying what the thing looks, sounds, smells and feels like. World, city and faction notes say what the place and its people look like. The folders `The Force`, `Combat`, `Daily Life` and `Places` hold notes of the same kind: what using the Force is like, how fights go, what ordinary objects are like, and what typical towns, strongholds, tombs and stations look like.

**Phrase triggers.** Some notes fire on a phrase instead of a name. "With the Force" brings in Telekinesis; "through the Force" and "in the Force" bring in Force Sense. `Common Materials` fires on Earth words (steel, glass, paper, coffee) and supplies the in-world ones.

**Species.** Each species has its own note in `Species`, fired by its name: what its people look and sound like and what they are known for. Homeworld notes describe the place and fire on the world's name.

**Story folder.** Notes that belong to one particular plot live in `Story` and nowhere else: the local area, the people, the forces and the situation at the start. They carry `basis: story`. The world notes never refer to them, so the folder can be switched off, replaced or deleted without touching the world. `Story/_Author` holds notes for the author only, set to off.

**Triggers.** A keyword note fires on its file name, its `aliases`, or its `keys`. Matching ignores case, needs whole words, and accepts a plural or possessive ending. File names are singular for that reason (Hutt, Droid, Holocron).

**No bare "Jedi", "Sith" or "Republic" triggers.** Those words appear in nearly every paragraph, so their basics live in the always-on notes and the keyword notes use narrower terms (Padawan, Sith Lord, Senate).

**Links.** The first mention of another note is a wikilink so the Obsidian graph works. The Writing App strips link markup before sending.

**The `basis` field** in each note's front matter says where the content comes from:
- `legends`: stated in the old Expanded Universe.
- `extrapolated`: Legends facts carried into this period, where Legends itself is silent.
- `invented`: new for this vault. The Index lists all of them.

**Notes in `_Meta`** carry `lore: off` and are never sent to the model.
