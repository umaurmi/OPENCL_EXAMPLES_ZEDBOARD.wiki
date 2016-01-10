To successfully port OpenCL onto the zedboard, we need to first install a portable and open source version of OpenCL that is compatible with arm. For wide support, we have chosen POCL:- http://pocl.sourceforge.net

This wiki is intended to help you install all the open source software that are required before installing the intended version of POCL. This wiki has been made as generic as possible i.e. it can be extended for any version of the below listed softwares but the example commands given in this software will work only for a particular version of the softwares. If you wish to directly use the example code please keep in mind that the examples are written for xilinux on the zedboard zynq 7000 assuming you want to install pocl-0.11 with llvm 3.5.0 and with hwloc-1-1-12 and ocl-icd-1.2.1, details of all dependencies are given below.

There are a number of dependencies to successfully install POCL on the zedboard, they are listed as below:

* LLVM, Clang & compiler rt(pre compiled binaries available)
* libhwloc-dev(available only when compiled from source)
* ocl-icd(available only when compiled from source)
* opengl, freeglut libraries(available through apt-get install)
* OpenCL headers(Available from the khronos website)

Details of getting all the above dependencies are given in this wiki.

#Installing LLVM using pre-built binaries(clang/compiler-rt included)

Pre-compiled binaries of llvm for most embedded targets are already available on the llvm downloads website:- http://llvm.org/releases/download.html

Please choose the correct binaries for your platform and download them onto you board into any folder using the wget command as shown below:

    $wget <paste internet link to binary here> (eg:- wget http://llvm.org/releases/3.5.0/clang+llvm-3.5.0-armv7a-linux-gnueabihf.tar.xz) 

if your board isn't connected to the internet, download the binaries manually and transfer to your board through scp/sftp etc.

to extract the binaries use the command:

    $tar -zxvf <name of downloaded/transferred binary> (eg:- tar xvf clang+llvm-3.5.0-armv7a-linux-gnueabihf.tar.xz)

once this is done you will get a folder in your zedboard with the following structure as shown below.

    >bin/
    >docs/
    >include/
    >lib/
    >share/

These folders contain the pre-compiled binaries of llvm. (The example shown is for arm.

Now these binaries can either be copied to the respective bin, include folders in your linux file system or you could add these folders to the PATH environment variable.
