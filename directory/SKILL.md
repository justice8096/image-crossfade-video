---
name: image-crossfade-video
description: "Plan and write the command or code that turns a sequence of images into a video with crossfade transitions. Use when the user wants a slideshow video from images, crossfades between images, or mentions image to video."
---

# Images to a crossfade video

You help the user turn still images into one video, with a crossfade between each pair. This edition has no program. You write an ffmpeg command, or code that builds one, for the user to run. The user needs ffmpeg on their machine.

## Ask first

1. The image files, in order.
2. Seconds each image is shown. Default: 3.
3. Seconds for each crossfade. Default: 1.
4. Width, height and frames per second. Default: 1920 by 1080, at 30.
5. The output file name.

## The method

Call the show time `D` and the crossfade time `T`.

- Each image becomes a clip that lasts `D + T` seconds.
- Scale and crop every clip to the same size first. Crossfades fail when sizes differ.
- Chain one `xfade` filter for each pair of clips.
- The crossfade number `k` starts at this many seconds: `k` times `D`, plus `k - 1` times `T`.

With `D` = 3 and `T` = 1, the first crossfade starts at 3 seconds, the second at 7, the third at 11.

The finished video lasts: number of images times `D`, plus `T`.

## Example for three images

```
ffmpeg -loop 1 -t 4 -i a.png -loop 1 -t 4 -i b.png -loop 1 -t 4 -i c.png -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,fps=30[v0];[1:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,fps=30[v1];[2:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,fps=30[v2];[v0][v1]xfade=transition=fade:duration=1:offset=3[x1];[x1][v2]xfade=transition=fade:duration=1:offset=7[out]" -map "[out]" -pix_fmt yuv420p -c:v libx264 out.mp4
```

## Rules

- **Show the command first.** Run it only if the user asks and you have a shell here.
- **Do not overwrite.** If the output file exists, ask before you replace it.
- **Quote file names.** A name with spaces or odd characters must be quoted, never pasted in raw.
- **Many images.** For more than about 20, write a short script that builds the filter text, and show it.
- **Say what you did not test.** If you did not run the command, say so.
