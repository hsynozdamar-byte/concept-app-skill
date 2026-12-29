# concept-app

A small skill for Claude Code. It turns an app idea into a playable phone screen and a short looping video.

![Four concept apps side by side](preview.jpg)

These four came out of the same steps:

- **Black hole**: a focus timer. The longer you set it, the harder it pulls.
- **Kaleidoscope**: wallpapers made from your own photos.
- **Darkroom**: a few photos a month, developed into one collage.
- **Remembrall**: a reminder that turns red as the hour gets closer.

There is no magic in it. It is one page of notes on the order I work in and the mistakes I kept making. It does not
include the source of these four apps.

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
