# Sunderwood

An original 2D animated series about alchemy and what it costs, made entirely in code: the pixel art, the animation, the score and the dubbing. Everything here is released under **CC0**, so you can take it apart and reuse any of it.

![Episode One: The Gilded Debt](docs/stills/01-the-gilded-debt.png)

> Every ring an alchemist draws borrows from the land. Saltmere's Guild has been borrowing in secret for twenty years with banned Hollow circles, while posting notices that the land is sound. Two apprentices find out, and by the end of the season the town has to repay what it borrowed.

## Watch

Each episode is a single HTML file. Open it in a browser and press **Play episode**, with the sound on. No install or build step is needed.

| # | Episode | Length | Audio |
|---|---------|--------|-------|
| 1 | [The Gilded Debt](episodes/01-the-gilded-debt.html) | 5:23 | English · Tamil |
| 2 | [The Grey Ledger](episodes/02-the-grey-ledger.html) | 3:30 | English · Tamil |
| 3 | [Shaft Nine](episodes/03-shaft-nine.html) | 2:54 | English · Tamil |
| 4 | [Tobin's Price](episodes/04-tobins-price.html) | 2:44 | English · Tamil |
| 5–7 | Two Stones Down · The Assessor's Ledger · Payment in Full | | Planned ([season bible](bible/season-one.html)) |

Every episode has a 16:9 cut and a 9:16 Shorts cut. Switch with <kbd>V</kbd> or the **Frame** buttons, and switch the dub with <kbd>L</kbd>. If GitHub Pages is enabled on this repo, the same files are also at the site root ([index.html](index.html)).

<p>
  <img src="docs/stills/02-the-grey-ledger.png" width="49%" alt="Episode 2: the Guild closes Mira's workshop">
  <img src="docs/stills/03-shaft-nine.png" width="49%" alt="Episode 3: Rowan and Bram in the flooded workings">
</p>
<p>
  <img src="docs/stills/04-tobins-price.png" width="49%" alt="Episode 4: Tobin's ore cart in Saltmere at night">
</p>

## What's in the repo

| Path | What it is |
|------|------------|
| `episodes/` | The four finished episodes. Each is a self-contained player with captions, a chapter list, keyboard controls and both dubs. |
| `game/assay-day.html` | A playable prototype of the first scene (side-scroller: mining, alchemy rings, character creator). |
| `bible/season-one.html` | The season plan: 7 episodes, cast, a shot-by-shot board and outlines. |
| `art/asset-library.html` | The original pixel-art library and the craft rules it follows (16×16 grid, three-step ramps, shared palette). |
| `tools/sprite-studio.html` | A sprite-sheet viewer that auto-detects frames. |
| `tools/scene-composer.html` | A keyframe scene composer for sprite animation, with video export. |

## How it's made

- **Art.** Every picture is a sprite or tile from the Sunderwood library, composed into background plates by script. The palette, ramps and outline rules are documented in the asset library.
- **Animation.** A single [GSAP](https://gsap.com) timeline drives the cameras, actors and title cards. It is slaved to the soundtrack's clock, so picture and voice can't drift apart.
- **Voices.** English is [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) and Tamil is [AI4Bharat Indic-TTS](https://github.com/AI4Bharat/Indic-TTS), both run locally.
- **Score.** Synthesised in code. Sound effects are CC0 (see [CREDITS.md](CREDITS.md)).
- **Process.** Built in claude.ai with Claude as a collaborator: writing, art direction, code and review.

## Who makes this

<img src="docs/cameo/maker.gif" width="176" align="left" alt="Pixel-art self-portrait of the maker typing at a laptop">

One person at a laptop, after hours, working with Claude. Every sprite, scene and line of code here comes from that desk, including this self-portrait, drawn to the same rules as the cast (42-pixel rig, three-step ramps, dark violet outlines).

<br clear="left">

## Where it's going

1. **Finish the season.** Episodes 5–7 are outlined in the season bible.
2. **Turn the pipeline into reusable code.** Today each episode is one large HTML file with its media embedded. The next step is to split the sprite generator, scene composer, timeline and exporter into documented modules, so anyone can make their own episode.
3. **More languages.** Tamil came first. The dub pipeline is built to take more.
4. **Contributor guide** and CI that renders frames and checks them against the palette and grid rules.

## Contributing

Issues and pull requests are welcome, especially for translations, accessibility fixes and new sprites that follow the [craft rules](art/asset-library.html).

## License

The original work in this repository (story, characters, art, code and audio) is dedicated to the public domain under [CC0 1.0](LICENSE). Third-party libraries, fonts, voice models and sound effects keep their own licenses; see [CREDITS.md](CREDITS.md).
