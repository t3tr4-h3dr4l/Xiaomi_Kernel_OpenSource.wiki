### Adding ath10k support to xioami redmi note 7 pro, branch violet-p-oss...
Link to the original Xiaomi wiki...<br>
https://github.com/MiCode/Xiaomi_Kernel_OpenSource/wiki/How-to-compile-kernel-standalone<br>
### Build environment setup with Ubuntu Focal...<br>


I by no means am suggesting this might be the best the way to compile a kernel for your android device, this is just how i was able or almost able to do so.

##### Start by installing some dependencies...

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
       xsltproc unzip python3-pip device-tree-compiler



###### and then download some kernel source code, the first is from android...


***
     $ git clone https://android.googlesource.com/kernel/arm64/ \
     -b android-amber-intel-linux-4.7-pie   pie-kernel`
     $ cd pie-kernel`

###### or the second link is for xiaomi devices...

     $ git clone --depth=1 https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git \
     -b violet-p-oss        violet-p-oss
     $ cd violet-p-oss
***

###### and follow by setting up your toolchain find out what ABI you are on for your clang variables. As of June 2020 NDK-Release-r21 is current stable release going up to android ABI 29

     $ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 -b  pie-dev toolchain
     $ mkdir out
     $ export ARCH=arm64
     $ export SUBARCH=arm64
     $ export DTC_EXT=dtc 
     $ wget https://dl.google.com/android/repository/android-ndk-r21c-linux-x86_64.zip
     $ unzip android-ndk-r21c-linux-x86_64.zip
     $ export CLANG_TRIPLE={$PWD}/android-ndk-r21c/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android28
     $ export REAL_CC={$PWD}/android-ndk-r21c/toolchains/llvm/prebuilt/linux-x86_64/bin/clang
     $ export HOSTCC={$PWD}/android-ndk-r21c/toolchains/llvm/prebuilt/linux-x86_64/bin/clang
     $ export CC={$PWD}/android-ndk-r21c/toolchains/llvm/prebuilt/linux-x86_64/bin/clang

Im fairly new to this and it seems a little advanced, so i'll just be annotating my process. At first i was thinking that building a kernel for my specific phone would be the best approach, im coming to find out that matching toolchains is a nightmare though. So ill be going just a mainstream kernel that which i know what toolchain ill be needing without guessing. Once i get a successful build ill start adapting it to my devices needs.