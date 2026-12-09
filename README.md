# Image Crossfade Video

A Claude skill for turning a sequence of images into one video, with a crossfade between each pair.

It is a set of instructions for Claude. It holds no program. Claude writes an ffmpeg command, or code that builds one, and you run it. You need ffmpeg on your machine.

## What it covers

- How long each image shows, and how long each crossfade lasts
- Making every image the same size first
- Where each crossfade starts, worked out for you
- A full example command for three images

## How to use it

Ask Claude, for example: "make a slideshow video from the images in ./photos, 3 seconds each, with 1 second crossfades".

Claude shows the command before anything runs, and asks before it replaces a file.

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude reads the file names you give it. The video is made on your machine.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Library

This repository also holds a small program that runs the same checks without Claude. Its source is in `src/`, with tests in `tests/`.

## Licence

CC0-1.0. See `LICENSE`.
