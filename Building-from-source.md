## Debian / Ubuntu

First, install the required dependencies for the build:

    $ sudo apt install git build-essential qtbase5-dev qt5-qmake qtbase5-dev-tools libqt5svg5-dev

Run the following commands to clone the Cute Chess repository and build the source:

    $ git clone https://github.com/cutechess/cutechess.git
    $ cd cutechess
    $ qmake
    $ make

Optionally, you can create plain-text and HTML versions of the manuals with `mandoc`:

    $ sudo apt install mandoc
    $ cd cutechess
    $ qmake
    $ make doc-html
    $ make doc-txt

## macOS

There are several ways to install Qt on macOS. The most common installation methods are using the [official Qt installer](https://www.qt.io/download-qt-installer) or through [Homebrew](https://brew.sh/). These instructions assume *Homebrew*.

First, [install Homebrew](https://docs.brew.sh/Installation). The Homebrew installation will go through installing the Xcode command-line tools which include `git` and the required build environment.

Install Qt with Homebrew:

    $ brew install qt

Run the following commands to clone the Cute Chess repository and build the source:

    $ git clone https://github.com/cutechess/cutechess.git
    $ cd cutechess
    $ qmake
    $ make

Optionally, you can create plain-text and HTML versions of the manuals with `mandoc`:

    $ brew install mandoc
    $ cd cutechess
    $ qmake
    $ make doc-html
    $ make doc-txt

## Windows

There are several compiler options on Windows. The most common ones are GNU GCC and Microsoft Visual Studio C/C++ compiler. These instructions assume GCC through MinGW.

First, [install Qt](https://www.qt.io/download-qt-installer). Select *MinGW* (32-bit or 64-bit depending on your OS) during installation.

The quickest way to get the Cute Chess source code on Windows is to download the source code archive either from the [master branch](https://github.com/cutechess/cutechess/archive/master.zip) or from one of the [releases](https://github.com/cutechess/cutechess/archive/master.zip). Installing Git on Windows is out of scope of this document.

Launch the Qt build environment from the Start menu. The executable is named after the Qt version and compiler, for example *Qt 5.12.9 (MinGW 7.3.0 64-bit)*. Browse to the root directory of the Cute Chess source code and execute the following commands:

    $ qmake
    $ mingw32-make

Alternatively, you may use the *Qt Creator* tool to build Cute Chess. Qt Creator is installed by default when you use the Qt installer. Open the `cutechess.pro` project in Qt Creator and click **Build** - **Build project "cutechess"**. Click **Build** - **Open Build and Run Kit Selector...** to switch between running the command-line and GUI versions of Cute Chess.