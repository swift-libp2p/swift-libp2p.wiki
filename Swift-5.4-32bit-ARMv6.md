## Interested in running swift 5.4 on a 32bit ARMv6 chip?
 - Raspberry Pi Classic, Zero, 2, 3, 4

### Download the Swift 5.4 prebuilt binary
- TODO 


### Dependencies 

In order to use the provided prebuilt binaries you'll need to install the following dependencies:

**Raspbian Buster, Ubuntu 18.04 and newer**

    sudo apt install clang libicu-dev libcurl4-nss-dev curl

Decompress the archive on the RaspberryPi, you'll find the Swift binaries in `usr/bin/` relative to where you decompressed the archive.

    tar -xzf <archivename.tgz>

Ensure that the path you decompressed to is in your `PATH` environment variable: `echo $PATH`. If it's not then add it to your path for your shell.

    PATH="$HOME/usr/bin:$PATH"

To permanently add this to your `PATH` variable, you can add the following block of code to the end of your `~/.profile` file:

    if [ -d "$HOME/usr/bin" ] ; then
        PATH="$HOME/usr/bin:$PATH"
    fi

Verify the swift version is setup: 

    $ swift --version
    
    Swift version 5.4 (swift-5.4-RELEASE)
    Target: armv6-unknown-linux-gnueabihf


### Credits 
https://github.com/uraimo/buildSwiftOnARM
