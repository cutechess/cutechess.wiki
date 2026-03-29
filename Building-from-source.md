## Debian / Ubuntu

First, install the required dependencies for the build:

    sudo apt install git build-essential cmake qt6-base-dev qt6-svg-dev qt6-base-dev-tools qt6-5compat-dev

Run the following commands to clone the Cute Chess repository and build the source:

    git clone https://github.com/cutechess/cutechess.git
    cd cutechess
    cmake -S . -B build
    cmake --build build

Plain-text and HTML versions of the manual pages are included in the `docs/`
directory.

## macOS

There are several ways to install Qt on macOS. The most common installation methods are using the [official Qt installer](https://www.qt.io/download-qt-installer) or through [Homebrew](https://brew.sh/). These instructions assume *Homebrew*.

First, [install Homebrew](https://docs.brew.sh/Installation). The Homebrew installation will go through installing the Xcode command-line tools which include `git` and the required build environment.

Install Qt and CMake with Homebrew:

    brew install cmake qt6 qt5compat

Run the following commands to clone the Cute Chess repository and build the source:

    git clone https://github.com/cutechess/cutechess.git
    cd cutechess
    cmake -S . -B build
    cmake --build build

Plain-text and HTML versions of the manual pages are included in the `docs/`
directory.

## Windows

There are several compiler options on Windows. The most common ones are GNU GCC and Microsoft Visual Studio C/C++ compiler. These instructions assume GCC through MinGW.

First, [install Qt](https://www.qt.io/download-qt-installer). Select *MinGW* (32-bit or 64-bit depending on your OS) during installation.

The quickest way to get the Cute Chess source code on Windows is to download the source code archive either from the [master branch](https://github.com/cutechess/cutechess/archive/master.zip) or from one of the [releases](https://github.com/cutechess/cutechess/releases). Installing Git on Windows is out of scope of this document.

You may use the *Qt Creator* tool to build Cute Chess. Qt Creator is installed by default when you use the Qt installer. Open the `CMakeLists.txt` in Qt Creator and click **Build** - **Build project "cutechess"**. Click **Build** - **Open Build and Run Kit Selector...** to switch between running the command-line and GUI versions of Cute Chess.
