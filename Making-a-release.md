# Making a release

Instructions on how to create a Cute Chess release on various operating systems.

## Windows
Instruction to make a Windows static release.

Download and install [MSYS2](http://msys2.github.io/) using the default settings. Use the 64 bit or 32 bit installer according your operating system and follow the official instructions to update the MSYS2 packages (here below the shortest way):
1. `pacman -Syuu` to update the core packages, at request close the console pushing the top-right X button
2. `pacman -Syuu` to update the other packages

### cutechess 64 bit
1. start a *MSYS2 MinGW 64-bit* console
2. write and start this script (or simply copy and execute all commands):

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123

  # update and install packages
  pacman -S --noconfirm zip git make mingw-w64-x86_64-gcc mingw-w64-x86_64-jasper mingw-w64-x86_64-qt5-static

  #  build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys64/mingw64/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  cd ..
  zip -j9 cutechess-win-64bit.zip cutechess/projects/cli/cutechess-cli.exe cutechess/projects/gui/cutechess.exe
  ```

### cutechess 32 bit
1. start a *MSYS2 MinGW 32-bit* console
2. write and start this script (or simply copy and execute all commands):

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123

  # update and install packages
  pacman -S --noconfirm zip git make mingw-w64-i686-gcc mingw-w64-i686-jasper mingw-w64-i686-qt5-static

  # build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys32/mingw32/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  cd ..
  zip -j9 cutechess-win-32bit.zip cutechess/projects/cli/cutechess-cli.exe cutechess/projects/gui/cutechess.exe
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

**tar.gz 32-bit**

**tar.gz 64-bit**