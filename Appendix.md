# How the Encoder Works

*Whitewater* works by recreating a video using HTML's `<canvas>` tag, frame-by-frame, from a series of images.

However, rather than save each frame as a standalone image, the encoder saves only the bare minimum needed to recreate a frame. It does this by looping through each video frame, and storing only the small areas that changed since the previous frame. Because of this, videos that work the best tend to be flat-color animations or ones shot on a tripod.

## Diffmaps

As the encoder works through the frames, it saves these small areas of difference in large grids we're calling `diffmaps` (ex: `diff_001.jpg`, `diff_002.jpg` … `diff_XXX.jpg`).

Each `diffmap` is made up of a 256 x 256 `blocks`, which are 8 x 8 pixels by default.

The 256 x 256 grid is fairly arbitrary, but strikes a nice balance between the size and number of diffmaps required per video.

The final JPEG quality of `diffmaps` can be set when encoding a video.

## Blocks

While looping through the video's frames, each 8 x 8 pixel section of a frame is compared against the corresponding section of the previous frame, and only saved to the `diffmap` if they are *different*.

### What makes two blocks different?

Whitewater uses the [root-mean-square (RMS) method](http://effbot.org/zone/pil-comparing-images.htm) for determining the similarity of two images. The two blocks are combined using a *difference* function and the RMS is calculated from the histogram of the resulting image. An RMS of 0 is perfectly identical. The default threshhold for difference in the encoder is an RMS value of 1.0, but this can be changed.

### Why 8 x 8?

The default file format is JPEG, so 8 x 8 blocks are used because that is the block size JPEG uses when compressing images. Using a different size may cause noticable and seemingly random artifacting in the video.

## `manifest.json`

The encoder creates a file called `manifest.json` that is used by Whitewater Player to reassemble the video.

It stores metadata about the original video — FPS, frame count and pixel dimensions — and information about the resulting package of files — number of diffmaps, grid size, image format and encoder version.

Information about the placement of blocks is stored in `manifest.json` as a series of 5-digit, base 64 numbers, which acts as a guide to reassembling the video in the browser.


# Video File Structure

```
└── [video_name]
    ├── manifest.json
    ├── first.jpg
    ├── diff_001.jpg
    ├── diff_002.jpg
    │   …
    └── diff_XXX.jpg
```

# History

Whitewater was conceived and created to mitigate an issue that arose when developing http://thisalso.com in late 2015. The site was video-heavy, and while some could be excluded from mobile, the ones that remained didn't make sense inside of a player. We didn't want to resort to animated GIFs due to their lack of an API to control them, and so *Whitewater* was born.