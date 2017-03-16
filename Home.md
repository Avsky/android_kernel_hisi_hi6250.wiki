# Welcome to the Veno kernel wiki!

## Building the kernel

I assume you have a Linux setup with all necessary tools installed. 

First, acquire the toolchain (AOSP in this case):

    git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9

Now clone the kernel repo itself:

    git clone https://github.com/Avsky/android_kernel_huawei_hi6250.git -b master

Or if you would like to get a kernel closer to stock (only updated and fixed):

    git clone https://github.com/Avsky/android_kernel_huawei_hi6250.git -b stocklike

Now you have to add the toolchain into your *$PATH*:

    export PATH=$(pwd)/aarch64-linux-android-4.9/bin:$PATH

And let *make* know what we're compiling with:

    export CROSS_COMPILE=$(pwd)/aarch64-linux-android-4.9/bin/aarch64-linux-android-

Create a directory where compiled kernel will be placed:

    mkdir out

Switch to the kernel directory and build it!

    cd android_kernel_huawei_hi6250
    make ARCH=arm64 O=../out mrproper #execute it only on the first build
    make ARCH=arm64 O=../out merge_hi6250_defconfig
    make ARCH=arm64 O=../out -j4

Your kernel should now be in *out/arch/arm64/boot/Image.gz*, put it into a boot image and boot your phone!