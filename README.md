# Face detail

A Blender effect that adds wrinkles, folds and lip creases to a human face as real shape.

![An 80-year-old face in plain grey, without and with the detail](images/preview.jpg)

- **Real shape,** so wrinkles hold up in close-ups and in any light
- **Grows with age,** from smooth to deeply lined
- **Follows expressions:** smiling, frowning and raising a brow deepen the lines they make in life
- **CC0:** free for anything, with no credit needed

## How to use it

Add the **Face detail** node group from `Face detail.blend` below the Human body modifier, and give both the same Age and expression values. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Age | In years. Wrinkles grow with it | 0 to 100 |
| Wrinkles | How lined the face is for its age | 0 to 2 |
| Lip creases |  | 0 to 2 |
| Unevenness | Slight lumps under the skin | 0 to 2 |
| Smile left | Deepens the lines a smile makes | 0 to 1 |
| Smile right |  | 0 to 1 |
| Brow up left | Deepens the lines a raised brow makes | 0 to 1 |
| Brow up right |  | 0 to 1 |
| Frown | Deepens the lines between the brows | 0 to 1 |
| Worry | Deepens the lines in the middle of the forehead | 0 to 1 |
| Seed | Different lines for each person | 0 to 1000 |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |

## Limits

- Its places are measured for Human body, so it doesn't fit other meshes.

## Where it comes from

It was made by eye, from general knowledge of how faces age.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.4.1:** lists the settings that move something. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.4.0:** Age now starts at birth. Nothing changes from 2 up
- **1.3.0:** Age now starts at 2. Children have almost no lines, and paler lips. Nothing changes from 18 up
- **1.2.0:** Age now runs from 18 to 100. Nothing changes between 25 and 90
- **1.1.0:** adds Brow up left, Brow up right, Frown and Worry, which deepen the lines on the forehead. The lip colour reaches the corners of the mouth
- **1.0.0:** first version
