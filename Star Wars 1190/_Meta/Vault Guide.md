---
lore: off
basis: extrapolated
---
# Vault Guide

How this vault is set up for the Writing App.

**The present.** Every note is written as of roughly 1190 BBY, forty years after Belia Darzu's death. Notes describe the present and the past only. Nothing later than the present appears anywhere in the lore notes.

**Dates.** Lore notes never say "BBY"; they count in years ago, so the model does not put out-of-world dating into prose. If you move the present, the "years ago" figures need the same shift. The Timeline note has every date in both forms.

**Always-on notes.** The seven notes in `00 Always` carry `lore: always`. Together they cost about 750 tokens. Five describe the setting; `Jedi Character` and `Sith Character` tell the model how those people behave and speak. Everything else is `lore: keyword`.

**Triggers.** A keyword note fires on its file name, its `aliases`, or its `keys`. Matching ignores case, needs whole words, and accepts a plural or possessive ending. File names are singular for that reason (Hutt, Droid, Holocron).

**No bare "Jedi", "Sith" or "Republic" triggers.** Those words appear in nearly every paragraph, so their basics live in the always-on notes and the keyword notes use narrower terms (Padawan, Sith Lord, Senate).

**Links.** The first mention of another note is a wikilink so the Obsidian graph works. The Writing App strips link markup before sending.

**The `basis` field** in each note's front matter says where the content comes from:
- `legends`: stated in the old Expanded Universe.
- `extrapolated`: Legends facts carried into this period, where Legends itself is silent.
- `invented`: new for this vault. The Index lists all of them.

**Notes in `_Meta`** carry `lore: off` and are never sent to the model.
