## Libraries

FERS depends on a number of external libraries, which you need to install before attempting to build FERS. The libraries you need to have installed are:

* Boost (at least boost::threads, boost::system and boost::random header) which is available freely from http://www.boost.org
* FFTW3, which is available freely from http://www.fftw.org
* HDF5
* TinyXML, which is available freely from http://sourceforge.net/projects/tinyxml/
* CMake, which is available freely from https://cmake.org/

On a Debian or Ubuntu system (or pretty much any other decent GNU/Linux distribution) these libraries should be available pre-packaged for your installing pleasure. These can be installed using the following commands in the Terminal:

```bash
sudo apt-get install libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake cmake-qt-gui python-all-dev libtinyxml-dev
cd /usr/lib/x86_64-linux-gnu
sudo ln -sf libhdf5_serial.so libhdf5.so
sudo ln -sf libhdf5_serial_hl.so libhdf5_hl.so
```

**Note:** Previous versions of FERS ran into a compile error due to updates to the HDF5 library. The latter two lines are therefore necessary so as to avoid these complications, and they should allow FERS to be compiled without issue on any installation of Linux. This was specifically tested on the latest versions of Ubuntu and Debian, namely Ubuntu 18.04 and Debian 10.0 (recommended).

## Installing FERS

To install FERS on a Linux-based system:

* Download and extract the FERS repository
* Navigate to the extracted directory (by default: `cd fers/`)
* Enter the following commands in the Terminal:

```bash
mkdir build
cd build
cmake ../
make
```

A "fers" binary will be then be placed in the "/fers/src" directory which can be copied to a location of your choice. This can then be accessed using the ```./fers <input.fersxml>``` command in the "/fers/src" folder.

FERS can also be built in debug mode by replacing the ```bashcmake ../``` with ```bashcmake -DCMAKE_BUILD_TYPE=Debug ../```. It is recommended that separate build folders be used for release and debug builds.

To install FERS as a system-wide program, the following commands can be used:

```bash
sudo make install
sudo ldconfig
```

FERS can then be accessed anywhere on the system by simply typing "fers" into the Terminal.