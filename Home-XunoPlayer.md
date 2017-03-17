![XunoPlayer](http://www.xuno.com/images/XunoPlayer.png) 

Welcome to the Xuno-QtAV wiki!

This is a forked project of [wang-bin/QtAV](https://github.com/wang-bin/QtAV) with enhanced user functions and low overhead Adaptive Upscaling for large screen resolutions. XunoPlayer has been optimized for High quality Quality 10-bit YUV444 HEVC video upscaled to 4K using w1920 in the 4-6mbps range and w2560 in the 6-8mbps range.

Releases: https://github.com/Xuno/Xuno-QtAV/releases

#XunoPlayer™  v0.2.8-1.11.0 features

1. XunoBrowser™ - embedded browser that displays remote HTML based graphical playlist 
1. Added OpenGL - Menu/Color space control (OpenGL Shaders):
 * GammaRGB
 * Sharpen
1. Menu/Color space presets, load/save four different settings
1. Load remote dynamic filter configuration settings for each selected video file
1. Low overhead Adaptive Upscaling for large screen resolutions
1. Menu/Playlist improvement by using http:// information
1. Preset buttons for x1.5 & x2 upscaling
1. Forced native resolution in smaller windows (N button)
1. Zoom/Pan video by mouse, ESC exits from Full Screen mode
1. Image sequence playback and Frame Extractor
1. Clock timing options
1. Floating Controls for Dual Display i.e. video on projector with controls on monitor 

Main Menu

![](http://www.xuno.com/images/github/xplayer-01.png)

XunoBrowser™ loading

![](http://www.xuno.com/images/github/xplayer-03.png)

XunoBrowser™

![](http://www.xuno.com/images/github/xplayer-04.png)

Web links for XunoBrowser™:

![xuno_weblink](https://cloud.githubusercontent.com/assets/9219334/6201507/42588f10-b4b7-11e4-8b6e-9779f0ed5ae3.PNG)

Setup customization:

![xuno_setup_weblink](https://cloud.githubusercontent.com/assets/9219334/6201508/4d55f718-b4b7-11e4-86cb-81694f535f03.PNG)

.config for Custom filters:

![2014-12-17 2-00-57](https://cloud.githubusercontent.com/assets/9219334/5464449/3b0b5b7a-8591-11e4-97f2-32d3acffc54c.png)

Playing and Extracting Image Sequences:

Select Image sequence in the Menu.

![2014-12-13 2-10-34](https://cloud.githubusercontent.com/assets/9219334/5421492/5b58c5a6-826d-11e4-972d-8fbf94a921ea.png)

![xuno-013b](https://cloud.githubusercontent.com/assets/9219334/7149105/1ea464a2-e312-11e4-8b1a-17242ee2e428.PNG)

For generating Image Sequences an optional "Frame Extractor"  menu was added that sets Start Frame and End Frame time slice of a video file.

This menu is placed under the time-line so frames can be visually selected with single frame precision and is opened by clicking the "Enable Frame Extractor" button in /Menu/Image Sequence

![xuno-013](https://cloud.githubusercontent.com/assets/9219334/7148876/f26250f4-e30f-11e4-93b7-fe097f2839a2.PNG)

Defined region of frames to be extracted is marked as a red line in time-line. This region can be played by pressing special play button.

![xuno-013d](https://cloud.githubusercontent.com/assets/9219334/7261237/bcbbd592-e878-11e4-8dfb-0e391e9fe11c.PNG) 

Floating XunoPlayer Controls

![xuno-017-3](https://cloud.githubusercontent.com/assets/9219334/9124157/4bd6b350-3c9d-11e5-9578-dc9fb5009390.PNG)
![xuno-017-1](https://cloud.githubusercontent.com/assets/9219334/9124165/57d76122-3c9d-11e5-8ab7-ae006e9b478e.PNG)