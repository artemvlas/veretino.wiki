### Dependencies
_Since v0.6.0 compression of db files has been added._\
To build new versions, linking the [QMicroz](https://github.com/artemvlas/qmicroz) library is required.\
Arch Linux (and similar) users can simply run the installation script for this library.\
On Windows (and other OS) need to build and link the library manually (this is, however, trivial).\
_Example: if the file [libqmicroz.dll] is located in the 'lib' folder, you need to add [link_directories("lib")] to CMakeLists.txt._

### Build
* Download and extract the source code or type in the terminal:

      git clone https://github.com/artemvlas/veretino

* execute 'scripts/make_install.sh' [tested on Arch Linux]
* Or do it yourself:

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release
      make -j$(nproc)
      sudo make install