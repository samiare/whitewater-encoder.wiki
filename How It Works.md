# A Brief Explanation

*Whitewater* converts recreates videos using HTML's `<canvas>` tag, frame-by-frame, from a series of images.

However, rather than save each frame as a standalone image, the encoder saves only the bare minimum needed to recreate a frame. It does this by looping through each video frame, and storing only the small areas that changed since the previous frame.


# Output

```
└── [video_name]
    ├── manifest.json
    ├── first.jpg
    ├── diff_001.jpg
    ├── diff_002.jpg
    │   …
    └── diff_XXX.jpg
```