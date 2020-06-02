### Adding ath10k support to xioami redmi note 7 pro, branch violet-p-oss...
Link to the original Xiaomi wiki...<br>
https://github.com/MiCode/Xiaomi_Kernel_OpenSource/wiki/How-to-compile-kernel-standalone<br>
### Build environment setup under WSL with Ubuntu...<br>

     $ sudo apt update
     $ sudo apt upgrade
     $ sudo apt-get install git ccache automake flex lzop bison \
       gperf build-essential zip curl zlib1g-dev  \
       g++-multilib  libxml2-utils bzip2 libbz2-dev \
       libbz2-1.0 libghc-bzlib-dev squashfs-tools pngcrush \
       schedtool dpkg-dev liblz4-tool make optipng maven libssl-dev \
       pwgen libswitch-perl policycoreutils minicom libxml-sax-base-perl \
       libxml-simple-perl bc libc6-dev-i386 lib32ncurses5-dev \
       x11proto-core-dev libx11-dev lib32z-dev libgl1-mesa-dev xsltproc unzip 
       xsltproc unzip python3-pip`
     $ sudo pip install networkx
TBD: Is 32bit support required under WSL for linux kernel compilation with the clang toolchain?


    $ git clone --depth=1 https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git -b perseus-p-oss perseus-p-oss
    $ cd perseus-p-oss
    $ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 
    toolchain
    $ mkdir out
    $ export ARCH=arm64
    $ export SUBARCH=arm64
    $ export DTC_EXT=dtc
    $ export CROSS_COMPILE=${PWD}/toolchain/bin/aarch64-linux-android-

    $ git clone --depth=1 https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git -b cepheus-p-oss cepheus-p-oss
    $ cd cepheus-p-oss
    $ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 
    toolchain
You must get llvm clang from qcom link. Download to host machine and copy it to working directory:

https://developer.qualcomm.com/download/sdllvm/snapdragon-llvm-compiler-android-linux64-609.tar.gz<br>
<br>`cp /mnt/c/Users/t3tra/Downloads/snapdragon-llvm-6.0.9-linux64.tar.gz .`