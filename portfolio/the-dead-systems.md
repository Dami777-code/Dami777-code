# The Dead Systems

**[Play in a desktop browser](https://the-dead-systems.naruto31100.chatgpt.site/)** · [Project notes](https://the-dead-systems.naruto31100.chatgpt.site/about)

A single-player strategy card game about keeping a failing cathedral-machine alive for one night shift. Pick **Begin Shift** to start the tutorial. Play with a mouse or keyboard. No download or account; progress is saved in your browser.

## Visual update

The demo has sharper text, a more vivid palette, reactive cathedral lighting, and a responsive game view. Click **Fullscreen** or press **F** to toggle it. The campaign rules and browser saves are unchanged.

## Design question

Can a repair be the right move now and the wrong one one turn later? Each turn gives you a limited budget. The systems keep decaying as you decide what to repair, which anomaly to stop, and what to leave for later.

## Engineering decision

I kept the TypeScript game rules separate from the Phaser interface so I could replay the same starting conditions and check balance changes without relying on timing or animations. The browser demo still uses the same gameplay rules. A saved run can be resumed after reloading.

## What was verified

The visual update passed TypeScript checks, 142 automated tests, a fixed-seed balance check, and the production build. Browser testing covered startup, the tutorial, turn progression, and a reload/resume in the preview build. No outside player feedback yet. The next question is whether first-time players understand the tradeoffs without coaching.

This repository is a portfolio write-up. The development repository and its history are private. The hosted build sends compiled JavaScript to your browser.
