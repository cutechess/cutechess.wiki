## Debian / Ubuntu

First, install the required dependencies for the build:

    # apt install git build-essential qt5-default libqt5svg5-dev

Run the following commands to clone the Cute Chess repository and build the source:

    $ git clone https://github.com/cutechess/cutechess.git
    $ cd cutechess
    $ qmake
    $ make

Optionally, you can create plain-text and HTML versions of the manuals with `mandoc`:

    # apt install mandoc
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