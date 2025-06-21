### Overview

The primary goal of this project is to successfully build a Linux system on a Raspberry Pi where a call to a device driver or kernel function (to /dev/aesdchar or an echo command for example) can be translated into a parallel program via MPI and executed on all cores at once. A secondary goal of this project is to see if we are able to translate that call to a device driver/system function into an actual executable parallel script that could be translated across the network - the idea being that the driver could serve as a 'verifier' of accurate code and then send the parallel program across the network to be executed.

### Target Build System

We will use Buildroot in order to get the system up and running, as I find that to be the easiest in working with when actually building the image, plus from a look at the documentation, it seems like it may be easiest to get working with on Raspberry Pi

### Hardware Platform

We will be using a Raspberry PI 5 4GB embedded device for the purposes of this project. This platform was chosen for a number of reasons: one, it was cheap. Two, the amount of memory on it is more forgiving, and three, it has four ARM64 cores. It having four ARM64 cores is very important, because we could potentially look at issues in performance/scaling as the number of cores increase and whether or not this is a good idea in the first place. In addition, we could look at core affinity, how the translation between cores -> memory works on embedded devices, or any potential negative interactions between the given MPI distribution and the Rasperry Pi itself.

### Open Source Projects Used

Other than Buildroot, the primary planned open source software that is going to be used is OpenMPI. OpenMPI has support for ARM64, where Intel MPI does not have support for ARM 64. MPICH also has ARM64 support, and would be suitable candidate for use in this project as well. 

### Previously Discussed Content

Aesdchar components could serve as an excellent intro step to attempting this project, and may see some use as they could serve as a 'verification' location for any parallel commands that are issued into the device.

### New Content

By far the largest amount of new content that may be covered here is in actually translating the build process to a physical piece of hardware, combined with attempting to make certain aspects of what we covered (issuing calls to aesdchar) into a parallel process. 

### Shared Material

There is no other shared material that is planned as of yet - this will be updated and reflected in commits if this changes

### Source Code Organization

Buildroot Repository will be located at: https://github.com/cu-ecen-aeld/final-project-widi9545

Application Code will be located in a subdirectory at: https://github.com/cu-ecen-aeld/final-project-widi9545/application 

### Schedule Page 

Link to Schedule here: https://github.com/users/widi9545/projects/1/views/1?groupedBy%5BcolumnId%5D=199527338

### Sprint 1 update

Acquired Raspberry PI and flashed Raspberry with simple Buildroot installation. Originally intended to flash it with an Ubuntu install, but after seeing a tutorial on installing custom images, decided to go with that. Overall was not that much more difficult, though it did take about an afternoons/early evenings amount of work. Next step though is actually getting my previous buildroot installations from course 2 working on the raspberry PI - that I see being much more difficult 

