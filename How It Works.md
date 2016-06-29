# A Brief Explanation

The Whitewater Encoder converts videos from actual video files into a series of images that the player can use to recreate a video using HTML's `<canvas>` tag.

However, rather than save each frame as a standalone image, which would be wasteful, the encoder only saves only a portion of each frame. Because one frame tends to be similar to the previous one, the encoder only has to store the pieces of a frame that have changed.


# Output Format

```
└── [video_name]
    ├── manifest.json
    ├── first.jpg
    ├── diff_001.jpg
    ├── diff_002.jpg
    │   …
    └── diff_XXX.jpg
```

#Glossary

## Blocks
Blocks represent a portion of a frame. Each frame is divided into a grid, determined by [blocksize](#blocksize) and each cell of that grid is considered one block. Blocks are compared against their corresponding block from the previous frame. If a block is "different enough" ([see RMS](#root-mean-square)) then it is stored in a [diffmap](#diffmaps) and it's position and frame information is stored in the [manifest](#manifest).

## Blocksize
Blocksize determines how big [blocks](#blocks) are, in pixels. The default is 8 × 8 primarily so that when [diffmaps](#diffmaps) are saved JPEG compression doesn't leak from one block into corresponding blocks (which are likely not in the same relative position in the original video frame).

Because of this, setting blocksize to anything other than 8 while using JPEG as the output format is not advisable since it will cause unintended and unnatural looking artifacting in your video.

## Diffmaps
These images store the graphical data needed to reassemble a video in a web browser. Diffmaps are all a predeterminded size based on the `grid` parameter (default: 256 [blocks](#blocks) squared) and fill up as the encoder runs through and save the blocks needed to reassemble the video. When one diffmap fills up, another is created.

The main consideration in changing `grid` size is finding a balance between the number of diffmaps created and their file size. For small videos you may find that only a single diffmap is created and it is only partially full. In that case you will want to rerun the encoder with a smaller `grid` size. In others you may find that too many diffmaps have been created and rather than handle that many HTTP requests you'd settle for larger files per request.

## Manifest
`manifest.json` stores data about the original video (such as length and dimensions) as well as the information needed by Whitewater Player to reassemble the video in a web browser.

## Root-Mean-Square
The [Root-Mean-Square (RMS)](http://effbot.org/zone/pil-comparing-images.htm) method is a way to determine the similarity of two images. It is used in Whitewater to determine whether two [blocks](#blocks) are different enough to store.

RMS works by combining two images using a *difference* function and then making a calculation based on the histogram of the resulting image. An RMS value of 0 is perfectly identical. The default threshhold for difference in the encoder is an RMS value of 1.0, but this can be changed.
