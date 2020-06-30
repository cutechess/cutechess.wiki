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

Optionally, you can run Cute Chess' unit tests:

    $ cd cutechess/projects/lib/tests
    $ qmake
    $ make
    $ make check

    $ cd cutechess/projects/lib/components/json/tests
    $ qmake
    $ make
    $ make check