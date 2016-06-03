`Whitewater()` can be imported from the `whitewater` module for use in your own scripts.

# Basic Usage

```python
from whitewater import Whitewater

encoder = Whitewater('path/to/video.mp4')
encoder.encode()
```

# Using with Options

```python
from whitewater import Whitewater

options = {quality: 50,
           threshold: 2.0,
           grid: 192}

encoder = Whitewater('path/to/video.mp4', options)
encoder.encode()
```

For a full list of options, see [Keyword Arguments](The Whitewater Class#keyword-arguments).
