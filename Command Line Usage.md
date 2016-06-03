`Whitewater` can be installed on your computer to be used via the command line.

```bash
$ whitewater <file>... [options]
$ whitewater (-h | --help | --version)
```

# Usage

```bash
$ whitewater path/to/video.mp4
```

## Options

```
--blocksize <size>   The width/height of a single grid cell when
                     checking one frame against the previous one.
--grid <size>        The size of the diffmap images in rows and
                     columns, not absolute pixels.
--quality <percent>  JPEG quality setting.
--threshold <rms>    RMS threshold for determining whether a single
                     cell of a frame is different from the previous
                     one.
--format <filetype>  File format to save diffmap images as.
```

For an explanation on the options and why you might want to tweak them, see the [Appendix](Appendix#how-the-encoder-works).
