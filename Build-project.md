In order to build the project you need the Qt min version 5.0.

In order to build project with static linking you need to build Qt from sources with defined static option.

1. You need installed mingw gcc 4.9, 7zip

2. Download the latest Qt, for example:

http://download.qt-project.org/official_releases/qt/5.5/5.5.0/single/qt-everywhere-opensource-src-5.5.0.7z

3. Open $QtDir\mkspecs\win32-g++\qmake.conf file and paste the following:

CONFIG += static

4. Go back to source dir and run the following commands ($PREFIX - the path were you want to install the static version of Qt):

cmd /c "configure.bat -static -debug-and-release -platform win32-g++ -prefix $PREFIX -qt-zlib -qt-pcre -qt-libpng -qt-libjpeg -qt-freetype -opengl desktop -qt-sql-sqlite -no-openssl -opensource -confirm-license  -make libs -nomake tools -nomake examples -nomake tests"
mingw32-make -k -j4
mingw32-make -k install

The compiling and installing will take a some time. After process completed you will be able to build project from QT Creator with static linking.