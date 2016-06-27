# Introduction

Whitewater is a solution to some of the limitations of mobile HTML5 video, including lack of inline playback and hit-or-miss implementation of HTML5 Video's Javascript API. It consists of two parts.

1. **[Whitewater Encoder](https://github.com/samiare/whitewater-encoder)**
   
   A command line tool and Python module that encodes videos into a bundle of files that can be read by the player to recrate video in an HTML `<canvas>` tag.

2. **[Whitewater Player](https://github.com/samiare/whitewater-player)**
   
   A Javascript library for playing videos prepared by encoder (standard video formats will not work). It offer a flexible API with playback methods, data about the current video and events.


# Features and Limitations

## 😀

- **Can** play, pause and stop video on mobile
- **Can** slow down video
- **Can** expose DOM events for developer use
- **Can** encode videos with various compression settings
- **Can** be used as a Python module in your own programs

## 😞

- **Cannot** seek to arbitrary points within a video
- **Cannot** play in reverse
- **Cannot** play audio


# Project Links

- [Example site](https://samiare.github.io/whitewater-player)
- [Whitewater Encoder on GitHub](https://github.com/samiare/whitewater-encoder)
- [Whitewater Encoder on PyPI](https://pypi.python.org/pypi/whitewater)
- [Whitewater Encoder documentation](https://github.com/samiare/whitewater-encoder/wiki)
- [Whitewater Player on GitHub](https://github.com/samiare/whitewater-player)
- [Whitewater Player documentation](https://github.com/samiare/whitewater-player/wiki)