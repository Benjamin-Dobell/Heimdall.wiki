This is intended to be a short guide for those unfamiliar with autotools. This guide does not cover installing the required dependencies.

# Linux
First move to a working directory, and clone the project.

    $ git clone git://github.com/Benjamin-Dobell/Heimdall.git

Enter the libpit directory, and build this library. This is statically linked, so it does not need to be installed.

    $ cd Heimdall/libpit
    $ ./autogen.sh
    $ ./configure
    $ make

Enter the heimdall directory, and build the main project. After the build is completed, we will install heimdall.

    $ cd ../heimdall
    $ ./autogen.sh
    $ ./configure
    $ make
    $ sudo make install

If you wish to install the frontend as well, enter the frontend directory and build/install heimdall-frontend.

    $ cd ../heimdall-frontend
    $ qmake heimdall-frontend.pro
    $ make
    $ sudo make install