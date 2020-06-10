### Adding ath10k support to xioami redmi note 7 pro, branch violet-p-oss...
Link to the original Xiaomi wiki...<br>
https://github.com/MiCode/Xiaomi_Kernel_OpenSource/wiki/How-to-compile-kernel-standalone<br>
### Build environment setup with Ubuntu Focal...<br>


I by no means am suggesting this might be the best the way to compile a kernel for your android device, this is just how i was able or almost able to do so.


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

     `$ git clone https://android.googlesource.com/kernel/arm64/ \
     -b android-amber-intel-linux-4.7-pie   pie-kernel`
     `$ cd pie-kernel`
     `or`
     `$ git clone --depth=1 https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git \
     -b violet-p-oss        violet-p-oss`
     `$ cd violet-p-oss`
     `and`
     `$ git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 -b  pie-dev toolchain`
     `$ mkdir out`
     `$ export ARCH=arm64`
     `$ export SUBARCH=arm64`
     `$ export DTC_EXT=dtc `
     `$ wget https://dl.google.com/android/repository/android-ndk-r21c-linux-x86_64.zip`
     `$ unzip android-ndk-r21c-linux-x86_64.zip`