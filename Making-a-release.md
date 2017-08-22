# Making a release

Instructions on how to create a Cute Chess release on various operating systems.

## Windows
Instruction to make a Windows static release.

Download and install [MSYS2](http://msys2.github.io/) using the default settings.
Use the 64 bit or 32 bit installer according your operating system and follow the official instructions to update the MSYS2 packages (here below the shortest way):
1. `pacman -Syuu` to update the core packages, at request close the console pushing the top-right X button
2. `pacman -Syuu` to update the other packages

MSYS2 provides 3 different shells:
* *MSYS2 MinGW 64-bit*, used to build 64 bit applications.
* *MSYS2 MinGW 32-bit*, used to build 32 bit applications.
* *MSYS2 MSYS*, used to build MSYS2 core packages.

The default setting installs MSYS2 in to *C:\msys64* folder, the user home is the folder *C:\msys64\home\\<your_username>* (*C:\msys32* for Windows 32 bit).

### cutechess 64 bit
1. start a *MSYS2 MinGW 64-bit* console
2. write this script with a text editor, name it `make_cute.sh`, and start the script with `bash make_cute.sh` (or simply copy and execute all commands with the console):

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123
  # start the script with: bash make_cute.sh

  # update and install packages
  pacman -S --noconfirm zip git make mingw-w64-x86_64-gcc mingw-w64-x86_64-jasper mingw-w64-x86_64-qt5-static

  #  build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys64/mingw64/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  zip -j9 ../cutechess-win-64bit.zip COPYING projects/cli/cutechess-cli.exe projects/gui/cutechess.exe
  ```

### cutechess 32 bit
1. start a *MSYS2 MinGW 32-bit* console
2. write this script with a text editor, name it `make_cute.sh`, and start the script with `bash make_cute.sh` (or simply copy and execute all commands with the console):

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123
  # start the script with: bash make_cute.sh

  # update and install packages
  pacman -S --noconfirm zip git make mingw-w64-i686-gcc mingw-w64-i686-jasper mingw-w64-i686-qt5-static

  # build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys32/mingw32/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  zip -j9 ../cutechess-win-32bit.zip COPYING projects/cli/cutechess-cli.exe projects/gui/cutechess.exe
  ```

## OS X

Build the project in release mode.

    $ make distclean
    $ qmake -config release
    $ make

Create a new directory for the release and copy the `cutechess-cli` binary to it.

    $ mkdir cutechess-cli-<version>; cd cutechess-cli-<version>
    $ cp ../projects/cli/cutechess-cli .

Copy the GPLv3 license file.

    $ cp ../COPYING .

Copy the CLOP Python script.

    $ cp ../tools/clop-cutechess-cli.py .

Copy the manuals in all formats (man, text and HTML) and the CSS style file. The `doc-html` and `doc-txt` Makefile targets can be used to build the manuals in text and HTML formats. Building requires `mandoc`.

    $ cp ../docs/cutechess-cli.6* ../docs/engines.json.5* ../docs/man-style.css .

Copy the QtCore library from the Qt installation directory.

    $ cp ~/Applications/Qt5.5.0/5.5/clang_64/lib/QtCore.framework/QtCore .

Create a `cutechess-cli.sh` with the following contents.

    #!/bin/sh
    appname=`basename $0 | sed s,\.sh$,,`
    dirname=`dirname $0`

    DYLD_LIBRARY_PATH="$dirname"
    export DYLD_LIBRARY_PATH
    "$dirname/$appname" "$@"

Make the script executable.

    $ chmod a+x cutechess-cli.sh

Create a final Zip file of the release directory.

    $ cd ..; zip -r cutechess-cli-<version>.zip cutechess-cli-<version>/

## GNU/Linux
Instruction to make a Linux release with Qt5 static.
Use Ubuntu 32 bit to build a 32 bit release, and Ubuntu 64 bit to build a 64 bit release.

If cutechess must be used on different Linux distro, use Ubuntu 14.04 in order to link to older version of shared libraries: cutechess-cli tested working with several Linux distro (Ubuntu, CentOS, Arch, Clear Linux) and Windows Subsystem for Linux.

Write and start this script:

  ```bash
  #!/bin/bash
  # https://wiki.qt.io/Building_Qt_5_from_Git
  # http://doc.qt.io/qt-5/linux-deployment.html
  
  # update and install packages
  sudo apt -y update && sudo apt -y full-upgrade
  sudo apt-get -y build-dep qt5-default
  sudo apt -y install libxcb-xinerama0-dev
  sudo apt -y install build-essential perl python git
  
  # build Qt5 static
  git clone git://code.qt.io/qt/qt5.git
  cd qt5
  git checkout 5.8
  perl init-repository
  sudo mkdir /opt/qt5-static
  ./configure -static -release -opensource -confirm-license -nomake examples -nomake tests -prefix /opt/qt5-static -no-icu
  make -j 4
  sudo make install

  # build cutechess-cli and cutechess
  cd
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  /opt/qt5-static/bin/qmake -config release
  make -j 4
  strip projects/cli/cutechess-cli
  strip projects/gui/cutechess
  tar -xzvf ../cutechess-linux-XXbit.tgz COPYING -C projects/cli/ cutechess-cli -C ../gui cutechess
  ```
