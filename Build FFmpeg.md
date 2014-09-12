## FFmpeg Build Script

I write a script to simplify the build. The script is in QtAV/scripts/build_ffmpeg.sh. It supports mingw gcc, msvc(2013), android, maemo5, maemo6(meego), sailfish os etc. Just put the script in ffmpeg source tree and run

    ./build_ffmpeg.sh

You can pass an argument `arg1` to the script, for example `./build_ffmpeg.sh android`. You may have to set some vars in `config-arg1.sh`.

For example build for android, you have to set

    NDK_ROOT=your/ndk/dir

in config-android.sh.

After building, the result headers and libs you need are in `sdk*`


## Build with VC 2013

Open vs prompt, go to msys' bin dir and run

    sh --login -i

Then your are ready to use bash environment and with VC environment. Then go to ffmpeg source dir and run './build_ffmpeg.sh vc'

if get error about gawk, just ignore `make -ki`

ref: http://ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows


## Additional Tools Required for Windows

Your msys may lack of some command line tools that ffmpeg build system needs, such as pr, od, install, pkg-config, nasm. You can download one of build-ffmpeg-win-additinal-tools_msys2/gnuwin32.7z here: https://sourceforge.net/projects/qtav/files/depends/

extract and append it's bin dir to PATH. then you can build ffmpeg with gcc or vc.

If you build with vc and not vs2013, you have to download [c99wrap](https://github.com/libav/c99-to-c89/)


[prebuilt FFmpeg](https://sourceforge.net/projects/qtav/files/depends/FFmpeg)