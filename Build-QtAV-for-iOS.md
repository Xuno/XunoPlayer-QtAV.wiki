## Building FFMPEG for iOS

First get the GAS preprocessor from:  
https://github.com/yuvi/gas-preprocessor

Install in /usr/local/bin/:

`sudo cp <path to gas-preprocessor.pl> /usr/local/bin/`  
`sudo chmod +x /usr/local/bin/gas-preprocessor.pl`

Now get this ffmpeg compile script to automatically compile for iOS:  
https://gist.github.com/m1entus/6983547

`cd <build-ffmpeg.sh location>`  
`chmod +x build-ffmpeg.sh`  
`./build-ffmpeg.sh`

When done copy the header and lib files to the iOS 7 SDK for easy use.

`sudo cp build/built/universal/lib/*.a <location to iOS sdk>/usr/lib/`  
`sudo cp -r build/built/universal/include/* <location to iOS sdk>/usr/include/`

Now you are ready to compile QtAV for iOS.

##  Building QtAV for iOS

Ensure STATICLINK (libQtAV.pro and libQmlAV.pro) is set to 1.

Disable the building of the examples and tests.

Now simply configure the QtAV project with your Qt iOS kit and build.

## Using QtAV for iOS

When building your app make sure you also link to the OpenAL framework and following libs:  
-all ffmpeg libs  
-QtAV libs  
-libz lib  
-bzip lib