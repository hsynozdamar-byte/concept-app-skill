---
name: concept-app
description: Design a small concept app around one physical object, build it as a playable phone screen in the browser, and film it as a short loop. Use when asked for a concept app, an app idea to post, or a UI demo video.
---

# Concept app

A concept app is one familiar job done with one real object. A focus timer becomes a black hole that swallows your
apps. A monthly photo diary becomes a roll of film with six shots on it.

Work in this order. Each step ends with something you can show.

## 1. Write the idea in four lines

- **Job**: what the person came to do, in words they would use. "Remind me to call mum."
- **Object**: the real thing that does it. It has to belong to the job, not decorate it.
- **Moment**: the second where the object proves it works. "The ball turns red when the hour comes."
- **Left over**: what the person still has afterwards. A wallpaper, a collage, an hour of quiet.

If a friend would ask "but what does it do?", change the idea before drawing anything.

## 2. Write the flow as steps

Open, choose, act, wait, result, and the way back to the start. For each step write what is on screen, what the
finger does and what changes because of it.

Then read it backwards. Every photo, name, number and date on the last screen must have been given in an earlier
step. If it was not, add the step or take the thing off the screen.

## 3. Build the main screen first

- One object fills most of the screen. The person turns it, drags it or taps it. It is not a picture above a list.
- One title, one short line under it, one main button in the same place on every screen.
- One accent colour, and it only marks what to do next.
- Settings change the object itself. More minutes means a stronger pull, not a bigger number beside the same picture.
- Use photos or renders for people, food and places. Code draws the interface and hard, lit objects.

Look at this screen before building the others. If it is weak, more screens will not save it.

## 4. Build it so it can be played and filmed

Build a 393 x 852 phone screen on one HTML page. Keep all state in one place and draw every frame from that state
and a time `t`, with no CSS transitions or timers of their own. The page then has two ways in:

- **Play**: a real pointer moves the state.
- **Film**: a list of timed touches moves the same state through the same functions.

One input path means the film can never show something the app cannot do.

## 5. Try it by hand

Go through the whole flow twice without reloading. Try the smallest and the largest choice, and the thing people do
wrong. Fix whatever stutters, jumps or gets cut off.

## 6. Film it

- 25 to 45 seconds, one full pass through the flow. Every touch is visible as a soft dot.
- End on the exact state you began with, so the video loops without a jump.
- Step `t` by 1/60 s, save each frame, then join them with ffmpeg. This stays smooth on a slow computer.
- Check the first frame alone. It is the thumbnail.
- When the app changes, film it again.

## 7. Post it

Two short lines: what it is, then what you do with it. No feature list.

"A focus timer built around a black hole."
"The longer you set it, the harder it pulls."
