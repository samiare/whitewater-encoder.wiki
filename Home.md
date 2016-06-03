# **Whitewater Encoder**: A Python library for encoding video for mobile

Whitewater Encoder converts video files into a special format readable by the [Whitewater Player](https://github.com/samiare/whitewater-player) Javascript library for playback on mobile devices.

###### Background

There are many limitations to HTML5 video on mobile devices, including the inability to display videos inline on iPhone and some Android phones, poor support for preloading and a lack of programmatic playback in some implementations.

###### Solution

This framework acts as a limited remedy to these limitations, with a few caveats of its own. Whitewater uses a Python script to convert videos into a series of optimized image files that can be reassembled in an HTML `<canvas>` tag to simulate video, complete with playback controls.

###### Disclaimer
Video playback is limited on mobile devices partially due to bandwidth concerns, and you should consider the impact that bypassing that will have on people viewing your site. Also…no audio.
