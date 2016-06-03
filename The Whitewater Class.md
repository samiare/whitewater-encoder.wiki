# Parameters

```python
class whitewater.Whitewater(path_to_file, **kwargs)
```

## Positional Arguments

Name | Type | Description
---- | :--: | -----------
`path_to_file` | `str` | A path to a video file.

## Keyword Arguments

Name | Type | Description | Default
---- | :--: | ----------- | -------
`blocksize` | `int` | The width/height of a single grid cell whcn checking one frame against the previous one. | `8`
`grid` | `int` | The size of the diffmap images (in rows and columns, not absolute pixels). | `256`
`quality` | `int` | JPEG quality setting (only applies when `format` is set to `"JPEG"`). | `75`
`threshold` | `float` | RMS threshold for determining whether a single cell of a frame is different from the previous one. | `1.0`
`format` | `str` | File format to save diffmap images as (either `"JPEG"`, `"PNG"` or `"GIF"`). | `"JPEG"`

For an explanation on the options and why you might want to tweak them, see [How It Works](Appendix#how-the-encoder-works).

# Methods

### `encode()`

Encodes a video file in the *Whitewater* format.

When called, this cycles through each frame of a video, preparing and then saving the output files into a directory with the same name as the input video.

###### Example

```python
>>> encoder = Whitewater('path/to/video.mp4', options)
>>> encoder.encode()
"Successfully encoded <video>"
```

### `exit(message)`

Exits the process and prints and error message.

###### Parameters

Name | Type | Description
---- | :--: | -----------
`message` | `str` | The error message to output.

# Hooks

Hooks allow you subclass `Whitewater()` in your own applications and "hook into" different moments in the encoding process.

### `_pre_encode_hook(self)`

Runs at the start of `encode()`.

### `_post_encode_hook(self)`

Runs after `encode()` finishes.

### `_pre_frame_hook(self, frame_number)`

Runs before each individual frame is analyzed.

### `_post_frame_hook(self, frame_number)`

Runs after each individual frame is analyzed.

### `_pre_save_hook(self)`

Runs directly before output files are saved.

### `_post_save_hook(self, filename_list)`

Runs after output files are saved.

###### Example

The command line interface uses various hooks to output progress updates.

```python
Class Encoder(Whitewater):
    def _pre_encode_hook(self):
        print 'Starting encoding process...'

    def _post_encode_hook(self):
        print 'Video finished!'

encoder = Encoder('path/to/video.mp4')    
```
