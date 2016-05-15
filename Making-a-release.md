# Making a release

Instructions on how to create a Cute Chess release on various operating systems.

## Windows

**Installer**

**zip**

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