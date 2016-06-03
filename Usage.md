Creating a new instance of `Whitewater()`:

```javascript
var video = new Whitewater(canvas, source [, options]);
```

# Arguments

Argument | Type | Description
-------- | :--: | -----------
`canvas` | `element` | A reference to the `<canvas>` element that will serve as the player.
`source` | `string` | A path to the video source.
`options` | `object` (optional) | An object of key/value pairs containing.


# Examples


##### Basic example

```html
<canvas id="video"></canvas>

<script>
    var canvas = document.getElementById('video');
    var source = 'path/to/video/';
    var video = new Whitewater(canvas, source);
</script>
```

##### Autoplay, loop and play/pause button

```html
<canvas id="video"></canvas>
<div id="button"></div>

<script>
    var canvas = document.getElementById('video');
    var source = 'path/to/video/';
    var button = document.getElementById('button');
    var video = new Whitewater(canvas, source, {autoplay: true, loop: true, controls: button});
</script>
```

##### Gallery that only plays one video at a time

```html
<canvas class="videos" data-source="path/to/video1/"></canvas>
<canvas class="videos" data-source="path/to/video2/"></canvas>
<canvas class="videos" data-source="path/to/video3/"></canvas>

<script>
    var videoElements = document.getElementsByClass('videos');
    
    var videos = [];
    
    for (var i = 0; i < videoElements.length; i++) {
        var elem = videoElements[i];
        var source = elem.getAttribute('data-source');
        var video = new Whitewater(elem, source);
        
        videos.push(video);
        
        elem.addEventListener('whitewaterplay', function(event) {
            // add logic here
        }, false);
    }
</script>
```

##### Checking for compatibility

*Whitewater* will check the client for compatibility behind the scenes and raise exceptions rather than continuously fail, but if you'd rather check compatibility on your own, the `Whitewater` class provides a `supported` attribute you can check before creating instances.

```javascript
if (Whitewater.supported) {
	// create Whitewater instances
} else {
	// fallback if Whitewater isn't supported
}
```