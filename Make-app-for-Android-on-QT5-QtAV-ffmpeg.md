This page will be translated into English, I write as it is.

OS для сборки Linux 32bit

Список нужного софта.
* OS Linux
* Android-SDK (Last)
* Android-NDK (r9d)
* Apache-ant (1.9.3)
* Qt (5.2.1)
* ffmpeg (2.2.1)
* QtCreator (3.1.0)
* QtAV (1.3.3 or last git)

Установку Linux, SDK, NDK и Ant пропустим, она стандартна. Не забываем обновить SDK tools, Platform-tools, Build-tools.

Я расположил все это в /opt
SDK - /opt/Android/sdk/
NDK - /opt/Android/ndk/
Ant - /opt/apache-ant

## Qt

Забираем исходники [Qt](http://qt-project.org/downloads), я собирал Qt версии 5.2.1
Замечу собирать Qt нужно под platform 19 иначе не соберется, после собственные приложения можно будет собирать под любую версию API.
Распаковываем qt-everywhere-opensource-src-5.2.1.tar.xz , заходим в исходники и запускаем скрипт для сборки самой Qt под платформу Android arm

Скрипт для сборки Qt

```
#!/bin/sh

unset QTDIR

NDK_TOOLCHAIN_VERSION=4.8
PLATFORM=19

export JAVA_HOME=/usr/lib/jdk1.6.0_45
PATH=$JAVA_HOME/bin:$PATH

export ANDROID_SDK_ROOT=/opt/Android/sdk
export ANDROID_NDK_ROOT=/opt/Android/ndk
export ANDROID_API_VERSION=android-$PLATFORM
export ANDROID_PLATFORM=$PLATFORM
export ANDROID_NDK_PLATFORM=android-$PLATFORM


./configure -v \
  -prefix /opt/qt5/arm \
  -xplatform android-g++ \
  -android-ndk /opt/Android/ndk \
  -android-sdk /opt/Android/sdk \
  -android-ndk-host linux-x86 \
  -android-toolchain-version $NDK_TOOLCHAIN_VERSION \
  -no-warnings-are-errors \
  -confirm-license \
  -opensource \
  -skip qttranslations \
  -skip qtwebkit \
  -skip qtserialport \
  -skip qtwebkit-examples \
  -nomake tests \
  -nomake examples

make
make install
```

Если все прошло удачно, то появится директория /opt/qt5/arm, там лежит сборка Qt под Android

## ffmpeg

Также качаем исходники [ffmpeg source](http://www.ffmpeg.org/download.html)
Я брал версию 2.2.1
Распаковываем архив и запускаем скрипт сборки.
Ключи возможно нужно будет подправить так как ваша система может отличаться от моей, для примера у меня Linux 32bit по этому в конфиге присутствует linux-x86, для 64bit нужно указать linux-x86_64

```
#!/bin/bash

NDK=/opt/Android/ndk
SYSROOT=$NDK/platforms/android-14/arch-arm/
TOOLCHAIN=$NDK/toolchains/arm-linux-androideabi-4.8/prebuilt/linux-x86

function build_one
{
./configure.ffmpeg-Android2 \
   --prefix=$PREFIX \
   --enable-shared \
   --disable-static \
   --disable-doc \
   --disable-ffmpeg \
   --disable-ffplay \
   --disable-ffprobe \
   --disable-ffserver \
   --disable-doc \
   --disable-symver \
   --disable-encoders \
   --enable-avdevice \
   --enable-avresample \
   --enable-runtime-cpudetect \
   --enable-memalign-hack \
   --enable-hwaccels \
   --cross-prefix=$TOOLCHAIN/bin/arm-linux-androideabi- \
   --target-os=linux \
   --arch=arm \
   --enable-cross-compile \
   --sysroot=$SYSROOT \
   --extra-cflags="-Os -fpic $ADDI_CFLAGS" \
   --extra-ldflags="$ADDI_LDFLAGS" $ADDITIONAL_CONFIGURE_FLAG

  make clean
  make
  make install
}

CPU=arm
PREFIX=/opt/qt5/arm
ADDI_CFLAGS="-marm"

build_one
```

В данном скрипте присутствует запуск стороннего скрипта **configure.ffmpeg-Android2**.
Дело в том что Android не поддерживает библиотеки вида libblablabla.so.55
по этому мы именуем библиотеки libblablabla-55.so

Вот патч для configure

```diff
--- ./configure.orig    2014-03-24 02:08:02.000000000 +0400
+++ ./configure.ffmpeg-Android2 2014-05-19 13:48:16.000000000 +0400
@@ -2516,10 +2516,19 @@
 SLIBSUF=".so"
 SLIBNAME='$(SLIBPREF)$(FULLNAME)$(SLIBSUF)'
 SLIBNAME_WITH_VERSION='$(SLIBNAME).$(LIBVERSION)'
-SLIBNAME_WITH_MAJOR='$(SLIBNAME).$(LIBMAJOR)'
+
+# ORIG
+#SLIBNAME_WITH_MAJOR='$(SLIBNAME).$(LIBMAJOR)'
+#LIB_INSTALL_EXTRA_CMD='$$(RANLIB) "$(LIBDIR)/$(LIBNAME)"'
+#SLIB_INSTALL_NAME='$(SLIBNAME_WITH_VERSION)'
+#SLIB_INSTALL_LINKS='$(SLIBNAME_WITH_MAJOR) $(SLIBNAME)'
+
+# NEW
+SLIBNAME_WITH_MAJOR='$(SLIBPREF)$(FULLNAME)-$(LIBMAJOR)$(SLIBSUF)'
 LIB_INSTALL_EXTRA_CMD='$$(RANLIB) "$(LIBDIR)/$(LIBNAME)"'
-SLIB_INSTALL_NAME='$(SLIBNAME_WITH_VERSION)'
-SLIB_INSTALL_LINKS='$(SLIBNAME_WITH_MAJOR) $(SLIBNAME)'
+SLIB_INSTALL_NAME='$(SLIBNAME_WITH_MAJOR)'
+SLIB_INSTALL_LINKS='$(SLIBNAME)'
+
 
 asflags_filter=echo
 cflags_filter=echo
```


После сборки в той-же директории /opt/qt5/arm будут находится библиотеки и заголовочные файлы ffmpeg под Android arm.


***


## QtCreator
Качаем бинарный архив [QtCreator](http://qt-project.org/downloads)
Я пользовался версией 3.1.0

Распаковываем куда вам удобней, для примера /opt/qtcreator

Настройка qtcreator минимальна, нужно прописать пути до sdk, ndk, ant и указать где лежит qmake
/opt/qt5/arm/bin/qmake

В интернете есть куча статей со скриншотами как это сделать.

## QtAV
Теперь самое главное!

Забираем QtAV

```
git clone https://github.com/wang-bin/QtAV
```
Возможно придется чуток подправить пути для тестов.
В директории QtAV/config.test/ содаем файл libpath.pri со следующим содержанием

```
LIBS += -L/opt/qt5/arm/lib
INCPATH += /opt/qt5/arm/include
```
Во всех тестах касающихся ffmpeg
* avcodec
* avformat
* avresample
* avutil
* swresample
* swscale

Я сделал вообще во всех тестах
добавляем строку в файлах QtAV/config.test/*/*.pro

```
include(../libpath.pri)
```

Возможно сделать прямее, но без явного указания где находится ffmpeg тесты не проходили и QtAV не собирался, отключать тесты я не хотел.

После запускаем QtCreator

```
/opt/qtcreator/bin/qtcreator.sh
```

И открываем проект QtAV файл QtAV.pro
Добавляем комплект Android для armeabi-v7a и собираем проект кнопкой с молотком.
Появится директория типа такой
**build-QtAV-Android_armeabi_v7a_GCC_4_8_Qt_5_2_1-Release**

У вас может быть другая в зависимости от вашего компилятора или вы самостоятельно дали другое название.
Т.е. у нас есть две директории

**QtAV** - исходники 
**build-QtAV-Android_armeabi_v7a_GCC_4_8_Qt_5_2_1-Release** - собранная версия

При рекомендуемом использовании QtAV в своем проекте у меня периодически возникали разного плана проблемы.
То дизайнер в qtcreator не видел модуля QtAV то не давал подключить сторонние библиотеки.
Мы интегрируем QtAV в сам Qt и в дальнейшем будем использовать его как любой другой модуль Qt.
Для этого надо скопировать некоторые файлы.

build-QtAV-Android_armeabi_v7a_GCC_4_8_Qt_5_2_1-Release/lib_linux_arm/*  => /opt/qt5/arm/lib
QtAV/src/QtAV => /opt/qt5/arm/include

Создать директорию /opt/qt5/arm/qml/QtAV и скопировать туда файлы из исходников
QtAV/qml/Video.qml
QtAV/qml/qmldir
И продублировать или сделать символическую ссылку
/opt/qt5/arm/lib/libQmlAV.so => /opt/qt5/arm/qml/QtAV/

После находясь в директории /opt/qt5/arm/qml/QtAV/
Создаем файл **plugins.qmltypes**

```
qmlplugindump -nonrelocatable QtAV 1.3
```
Создаем файл QtAV.pc в директории /opt/qt5/arm/lib/pkgconfig/

```
prefix=/opt/qt5/arm
exec_prefix=${prefix}
libdir=${prefix}/lib
includedir=${prefix}/include

Name: QtAV
Description: Qt AV Library
Version: 1.3.3
Libs: -L${libdir} -lQtAV
Libs.private: -L${libdir} -lQt5Core -lpthread
Cflags: -I${includedir}/QtAV -I${includedir}
Requires: Qt5Core Qt5OpenGL
```

Готово!

## Пробуем создать приложение.
Открываем qtcreator -> new project -> App -> App Qt Quick
Выбираем для примера Qt Quick 2.2
Ставим галочку на комплекте Android

Создастся чистый проект

```C
import QtQuick 2.2
import QtQuick.Window 2.1

Window {
    visible: true
    width: 360
    height: 360

    MouseArea {
        anchors.fill: parent
        onClicked: {
            Qt.quit();
        }
    }

    Text {
        text: qsTr("Hello World")
        anchors.centerIn: parent
    }
}
``` 

Меняем его на следующий код

```C
import QtQuick 2.2
import QtQuick.Window 2.1
import QtAV 1.3

Window {
    id: window1
    visible: true
    width: 360
    height: 360

    Text {
        height: 16
        text: qsTr("Qt+QtAV+FFmpeg")
        anchors.right: parent.right
        anchors.rightMargin: 13
        anchors.top: parent.top
        anchors.topMargin: 8
        anchors.horizontalCenter: parent.horizontalCenter
        anchors.horizontalCenterOffset: 68
    }

    VideoOutput {
                anchors.right: parent.right
                anchors.rightMargin: 13
                anchors.bottom: parent.bottom
                anchors.left: parent.left
                anchors.top: parent.top
                anchors.bottomMargin: 15
                anchors.leftMargin: 14
                anchors.topMargin: 60
                source: player
    }

    AVPlayer {
                id: player
                source: "http://blablabla/video/test.mp4"
    }

    MouseArea {
                anchors.rightMargin: 0
                anchors.bottomMargin: 0
                anchors.leftMargin: 0
                anchors.topMargin: 0
                anchors.fill: parent
                onClicked: {
                    player.play();
                }
    }
}
```

Создаем с помощью QtCreator **AndroidManifest** , подойдут настройки по умолчанию.

Добавляем в файл проекта *.pro 

```
android: LIBS += -L/opt/qt5/arm/lib/ \
                 -lQmlAV \
                 -lQtAV \
                 -lQt5OpenGL \
                 -lavcodec-55 \
                 -lavformat-55 \
                 -lavutil-52 \
                 -lswscale-2 \
                 -lswresample-0
```

Все можно запускать, появится выбор виртуальных устройств. Либо нужно будет выбрать из списка любое совместимое устройство или создать новое.

После в сборочной директории можно будет забрать APK 

build-XXXXXX-Android_armeabi_v7a_GCC_4_8_Qt_5_2_1-Release/android-build/bin/QtApp-debug.apk

