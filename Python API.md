**```class whitewater.Whitewater(path, **kwargs)```**

A class that handles the heavy lifting of converting videos into the required images and `manifest.json` file.

```python
from whitewater import Whitewater

encoder = Whitewater('path/to/video.mp4')
encoder.encode()
```

## Parameters

**Positional Argument**

Name | Type | Description
---- | :--: | -----------
`path_to_file` | `str` | A path to a video file.


**Keyword Arguments**

Name | Type | Description | Default
---- | :--: | ----------- | -------
`blocksize` | `int` | The width/height of a single grid cell when checking one frame against the previous one. [What is blocksize?](How It Works#blocksize) | `8`
`grid` | `int` | The size of the diffmap images in rows and columns, not absolute pixels. [What are diffmaps?](How It Works#diffmaps) | `256`
`quality` | `int` | JPEG quality setting (only applies when `format` is set to `"JPEG"`). | `75`
`threshold` | `float` | RMS threshold for determining whether a single block of a frame is different from the previous one. [What is RMS?](How It Works#root-mean-square) | `1.0`
`format` | `str` | File format to save diffmap images as (either `"JPEG"`, `"PNG"` or `"GIF"`). | `"JPEG"`

```python
from whitewater import Whitewater

options = {quality: 50,
           threshold: 2.0,
           grid: 192}

encoder = Whitewater('path/to/video.mp4', options)
encoder.encode()
```


## Methods

### `encode()`

Encodes a video file in the *Whitewater* format.

When called, this cycles through each frame of a video, preparing and then saving the output files into a directory with the same name as the input video.

```python
>>> encoder = Whitewater('path/to/video.mp4', options)
>>> encoder.encode()
"Successfully encoded <video>"
```

### `exit(message)`

Exits the process and prints and error message.

**Parameters**

- **message** `str`
   
   The error message to output.

## Hooks

Hooks allow you to "hook into" different moments in the encoding process when you subclass `Whitewater()` in your own applications.

### `_pre_encode_hook(self)`

Runs at the start of `encode()`.

### `_post_encode_hook(self)`

Runs after `encode()` finishes.

### `_pre_frame_hook(self, frame_number)`

Runs before each individual frame is analyzed.

- **frame_number** `int`
   
   The current frame to be processed.

### `_post_frame_hook(self, frame_number)`

Runs after each individual frame is analyzed.

- **frame_number** `int`
   
   The frame that just finished being processed.

### `_pre_save_hook(self)`

Runs directly before output files are saved.

### `_post_save_hook(self, filename_list)`

Runs after output files are saved.

- **filename_list** `list` of `str`s
   
   The names of the files created by the encoder.

**Using hooks to update the user:**

```python
Class MyEncoder(Whitewater):
    def _pre_encode_hook(self):
        print 'Starting encoding process...'

    def _post_encode_hook(self):
        print 'Video finished!'

encoder = MyEncoder('path/to/video.mp4')

...

encode.encode()
>>> Starting encoding process...
>>> Video finished!
```
