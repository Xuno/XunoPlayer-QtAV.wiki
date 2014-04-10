## FFmpeg Build Script

The script is in QtAV/scripts/build_ffmpeg.sh. It supports mingw gcc, msvc(2013), android, maemo5, maemo6(meego), sailfish os etc. It's very simple. Just put the script in ffmpeg source tree and run

    ./build_ffmpeg.sh

To cross build for android, maemo etc, you have to set some vars, for example NDK_ROOT for android. The vars can be set in android-config.sh, maemo5-config.sh etc.

ref: http://ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows

## Build FFmpeg With MSVC

The difficulty is compiling FFmpeg with msvc. The method can be found on the internet. But there is an easier way. When compiling the latest version of FFmpeg with mingw gcc, the *.lib are also created and installed in /usr/local/bin, which can be linked by msvc.  
For other libraries compiled with mingw gcc, we can link them in a similar way. I introduce how to use the portaudio library created by mingw gcc. If you compile portaudio with mingw gcc, portaudio.lib file will not be created. So we should create it manually. But the def file can be found in lib/.lib, it will not be installed by default. There is a powerful tool named _dlltool_, with which we can create a lib from a def file for vc, using the following command  
`dlltool -m i386 -d libportaudio-2.dll.def -l portaudio.lib -D libportaudio-2.dll`  
Then put portaudio.lib into /usr/local/lib and it will be found when linking.  
The compiled libraries with msvc support can be found [here](https://sourceforge.net/projects/qtav/files/depends)


## Build PortAudio

cmake is recommended. It's not difficult.


## Build QtAV

https://github.com/wang-bin/QtAV/wiki/Build-QtAV


