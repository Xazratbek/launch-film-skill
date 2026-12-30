# Launch film skill

One page of rules that helps Claude Code, Codex and other agents draw a launch film for your app from its screenshots.

![A film for an invented order book, drawn by Claude with this guide](media/brayer.gif)

Claude drew this film with the guide on this page, three screenshots, a logo and five facts. No template and no video service. Brayer, the app in it, is invented. [Watch it whole, beside three others](https://tadamotion.com/why-not-just-ask-claude?utm_source=github&utm_medium=readme&utm_campaign=guide).

## Install

```sh
npx skills add Xazratbek/launch-film-skill
```

Or copy the folder `skills/launch-film` into `.claude/skills/` of your project.

## Use

Put your screenshots and your logo in a folder, add a few facts about the product, and ask:

> Make me a 20 to 25 second launch video from the screenshots in this folder, with sound, in 16:9 and 9:16.

The agent picks its own tools. In my two test runs Claude wrote a Python program and used FFmpeg, so have both on your computer. One film took 12 to 13 minutes of its own work and cost about $2.70, by the estimate of Claude Code.

## Why this page exists

I sell a $29 kit that turns screenshots into launch films, and I wanted to know if one plain prompt does the same. Six AI judges saw three films each and did not know who made which.

| Made with | Judges who would post it |
| --- | --- |
| A prompt and a free skill (HyperFrames) | 4 of 6 |
| One plain prompt | 2 of 6 |
| My kit | 0 of 6 |

The better films had an idea that came from the product, and they pointed at one row. Mine showed whole tables. So I wrote down what the good films do. That is the page in this repository.

Then six other judges compared films made with this page alone and films made with the page and my kit. It ended three to three. The page did not need the kit.

The limits: I ran the test myself, the judges are AI agents, the app is invented, and there were two films for each way. The page was never compared directly with the plain prompt. The short paragraph before the heading in `SKILL.md` is new and was not in the test. Everything below it is the text that was tested.

All films, minutes, costs and faults: [tadamotion.com/why-not-just-ask-claude](https://tadamotion.com/why-not-just-ask-claude?utm_source=github&utm_medium=readme&utm_campaign=guide).

## If it goes wrong

Open an issue with a frame of your film and the line of the guide that did not help. I change the page when I see the same fault twice.

MIT license. Made by [Khazratbek Turdaliev](https://github.com/Xazratbek), who also makes [TadaMotion](https://tadamotion.com/?utm_source=github&utm_medium=readme&utm_campaign=guide).
