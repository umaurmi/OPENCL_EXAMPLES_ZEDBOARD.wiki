<p>Portable Computing Language (pocl) aims to become a MIT-licensed open source implementation of the OpenCL 
standard which can be easily adapted for new targets and devices, both for homogeneous
CPU and heterogenous GPUs/accelerators.</p>

<p>pocl uses  <a href="http://clang.llvm.org">Clang</a> as an OpenCL C frontend and 
<a href="http://llvm.org">LLVM</a> for the kernel compiler implementation, 
and as a portability layer. Thus, if your desired target has an LLVM backend, it
should be able to get OpenCL support easily by using pocl.</p>

<p>The goal is to accomplish improved performance portability using a  kernel 
compiler that can generate multi-work-item work-group functions that exploit 
various types of parallel hardware resources: VLIW, superscalar, SIMD, SIMT,
multicore, multithread ...</p>

<p>Additional purpose of the project is to serve as a research platform for issues 
in parallel programming on heterogeneous platforms.</p>



#Installing POCL

In order to install POCL first identify the <a href="http://pocl.sourceforge.net/download.html">version of POCL</a> that is suited for your application and install the corresponding version of LLVM as mentioned in the <a href="https://github.com/umaurmi/OPENCL_EXAMPLES_ZEDBOARD/wiki/Installing-POCL-dependencies-on-Ubuntu-linux-based-targets">dependencies wiki</a> 
From our trials we have noticed that higher versions of POCL are compatible with lower versions of llvm but not vice versa, hence always ensure that the POCL version you choose is >= LLVM version

P.S.:- For the implementation on the zedboard we have tried with POCL-0.11 and LLVM-3.5.0


To install POCL, first download the version of POCL from the <a href="http://pocl.sourceforge.net/download.html">Downloads page</a>. This can be done either using wget as shown below or you can manually download them from the internet and transfer to your target board using scp/sftp.

    $wget <download link of pocl version> (eg:- wget http://pocl.sourceforge.net/downloads/pocl-0.11.tar.gz)

Once you have downloaded the tarball, untar it using the tar command as below.

    $tar -zxvf <path to tarball> (eg:- tar -zxvf pocl-0.11.tar.gz)

After extraction use the following commands to install:


    > ./configure --prefix=/usr/local/pocl
    > make
    > sudo make install


If the configuration or installation fails for any reason, please make sure that all the dependencies have been installed properly and try again. 

For any other issues, please raise a github issue.

