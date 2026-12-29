# concept-app

A small skill for Claude Code. It turns an app idea into a playable phone screen and a short looping video.

![Fourteen concept apps](preview.jpg)

These fourteen came out of the same steps:

- **Remembrall**: a reminder that turns red as the hour gets closer.
- **Radio**: turn the dial, hear a station from another city.
- **Black hole**: a focus timer. The longer you set it, the harder it pulls.
- **Fridge magnets**: your trips as magnets on your own fridge.
- **Newspaper**: today's news on a front page that moves.
- **Game shelf**: the games you play, with the disc as your progress.
- **Darkroom**: a few photos a month, developed into one collage.
- **Cassette**: a tape that stops when you fall asleep.
- **Friend map**: your friends as footsteps on a parchment map.
- **Subscriptions**: tear the card to cancel it.
- **Boost**: pick a budget and a country, watch the post reach it.
- **Kaleidoscope**: wallpapers made from your own photos.
- **Letter**: say it out loud, it arrives and says it back.
- **Weather**: drag through the day and the window changes with it.

There is no magic in it. It is one page of notes on the order I work in and the mistakes I kept making. It does not
include the source of these apps.

## Install

```bash
git clone https://github.com/hsynozdamar-byte/concept-app-skill
cp -r concept-app-skill/concept-app ~/.claude/skills/
```

Then ask Claude Code for a concept app, for example: "Make a concept app for remembering to water my plants."

Filming needs [ffmpeg](https://ffmpeg.org).

The apps are concepts, not products. App icons and names in the picture belong to their owners.

## License

MIT
