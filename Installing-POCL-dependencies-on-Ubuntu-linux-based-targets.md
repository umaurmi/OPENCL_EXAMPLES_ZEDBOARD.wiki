To successfully port OpenCL onto the zedboard, we need to first install a portable and open source version of OpenCL that is compatible with arm. For wide support, we have chosen POCL:- http://pocl.sourceforge.net

This wiki is intended to help you install all the open source software that are required before installing the intended version of POCL. This wiki has been made as generic as possible i.e. it can be extended for any version of the below-listed software but the example commands given in this software will work only for a particular version of the software. If you wish to directly use the example code please keep in mind that the examples are written for xilinux on the zedboard zynq 7000 assuming you want to install pocl-0.11 with llvm 3.5.0 and with hwloc-1-1-12 and ocl-icd-1.2.1, details of all dependencies are given below.

There are a number of dependencies to successfully install POCL on the zedboard, they are listed as below:

* LLVM, Clang & compiler-rt(pre-compiled binaries available)
* libhwloc-dev(available only when compiled from source)
* ocl-icd(available only when compiled from source)
* OpenGL, freeglut libraries(available through apt-get install)
* OpenCL headers(Available from the Khronos website)

Details of getting all the above dependencies are given in this wiki.

#Installing LLVM using pre-built binaries(clang/compiler-rt included)

Before installing LLVM for POCL please identify the LLVM version that is compatible with the version of POCL intended for your application. 
From our trials we have noticed that higher versions of POCL are compatible with lower versions of llvm but not vice versa, hence always ensure that the POCL version you choose is >= LLVM version

Pre-compiled binaries of llvm for most embedded targets are already available on the llvm downloads website:- http://llvm.org/releases/download.html

Please choose the correct binaries for your platform and download them onto you board into any folder using the wget command as shown below:

    $wget <paste internet link to binary here> (eg:- wget http://llvm.org/releases/3.5.0/clang+llvm-3.5.0-armv7a-linux-gnueabihf.tar.xz) 

if your board isn't connected to the internet, download the binaries manually and transfer to your board through SCP/FTP etc.

to extract the binaries use the command:

        $$tar -zxvf <name of downloaded/transferred binary> (eg:- tar xvf clang+llvm-3.5.0-armv7a-linux-gnueabihf.tar.xz)

once this is done you will get a folder in your zedboard with the following structure as shown below.

    >bin/
    >docs/
    >include/
    >lib/
    >share/

These folders contain the pre-compiled binaries of llvm. (The example shown is for arm.

Now these binaries can either be copied to the respective bin, include folders in your linux file system or you could add these folders to the PATH environment variable.

In order to successfully make your system detect llvm, add the following locations to path as shown below,

    $export PATH=$PATH:<full path to bin>:<full path to include> (eg:- export PATH=$PATH:/Documents/llvm/clang+llvm-3.5.0-armv7a-linux-gnueabihf/bin/:/Documents/llvm/clang+llvm-3.5.0-armv7a-linux-gnueabihf/include/)

Also, the >lib folder must be added to the LD_LIBRARY_PATH environment variable as shown below.

    $export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<full path to lib> (eg:- export PATH=$PATH:/Documents/llvm/clang+llvm-3.5.0-armv7a-linux-gnueabihf/lib)

Please, not the example will not work if blindly copied, they are hints as to how you would paste the path in your target. For simplicity add the line in the .bashrc file such that it executes at startup else every time you reboot, the paths need to be set again.

Once all the steps above are done, you can check whether llvm works properly on your device by using the following command given below.

    $llvm-config --version


#Installing LLVM from source.

In case your device's pre-built binary isn't available on the llvm website then you would have to compile it from source, please use the wiki given below to do the same: 

https://github.com/pacs-course/pacs/wiki/Instructions-to-install-clang-3.1-on-ubuntu-12.04.1-and-12.10 


#Hardware locality (libhwloc-dev)
Hardware locality is a tool that is required by pocl. If you are trying to install it in a non-arm based target you can directly install it using apt-get libhwloc-dev.


For arm based targets, you need to compile it from source, steps are given below.

Download the latest stable version of hwloc from <a href="http://www.open-mpi.org/projects/hwloc/" target="_blank">http://www.open-mpi.org/projects/hwloc/</a>

Download the hwloc binaries using:

    $wget <internet link to download> (eg:- wget http://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.2.tar.gz)

The current stable version is hwloc-1.11.2 as shown in the example. If your target cannot access the internet, download the binaries separately and transfer them to your board using SCP/SFTP

extract the binaries using:

    $tar -zxvf <comprressed name of binary>  (eg:- tar -zxvf hwloc-1.11.2.tar.gz)

enter the extracted folder and run the following commands:

    >./configure
    >make
    >sudo make install


#OpenGL Headers
The OpenCL as well as OpenGL headers are required by the ocl-icd package which in turn is required by the the POCL package. In order to install the OpenGL headers just install the following packages using apt-get:

    $sudo apt-get install  freeglut3 freeglut3-dev libgles2-mesa-dev

#OpenCL Headers
In order to include the OpenCL header files while writing code, the opencl headers need to be found in /usr/include/CL in order to do this we must download the opencl headers from the <a href="https://www.khronos.org/registry/cl/" target="_blank">Khronos OpenCL Registry</a>

The version of POCL used by us supports version 1.2 of the OpenCL headers.

The headers need to be downloaded manually from the internet and placed in a folder named "CL" inside /usr/include. Please create this folder if necessary and paste all the header files(.h,.hpp) inside it for opencl code to be able to use.

#OpenCL ICD Loader(ocl-icd)
In order for opencl-c to function properly we need an opencl ICD loader. Khronos provides their own icd loader available on github, but in order to use the khronos version it must be patched as told in the POCL documentation for <a href="http://portablecl.org/docs/html/development.html#khronos-icd-loader" target="_blank">khronos-icd-loader</a>. 

Our implementation has been successfully tested with the free ocl-icd version which was also sourced from the pocl documentation:- <a href="http://portablecl.org/docs/html/development.html#ocl-icd" target="_blank">http://portablecl.org/docs/html/development.html#ocl-icd</a>. 

From the downloads page of ocl-icd first download the ocl-icd packahe onto your target as shown below:

    $wget <internet link of download> (eg:- wget https://forge.imag.fr/frs/download.php/213/ocl-icd-1.2.1.tar.gz)

P.S. we were able to successfully get it working with only version 1.2.1, so please be careful to check compatibility of the version of pocl, version of icd and version of opencl headers for your implementation.

Once the file is downloaded extract the contents with the tar command:

    $tar -zxvf <path to tarball> (eg:- tar -zxvf ocl-icd-1.2.1.tar.gz)

After extraction enter the ocl-icd directory, run the following commands to install.

    > ./configure
    > make
    > sudo make install


#Misc. Linux packages available through apt-get

Apart from the above listed dependencies also install the below listed miscellaneous dependencies required by pocl


    $sudo apt-get install g++ cmake build-essential libffi-dev libltdl-dev libtool libz-dev




