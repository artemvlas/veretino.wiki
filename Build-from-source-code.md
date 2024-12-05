* Download and extract the source code or type in the terminal:

      git clone https://github.com/artemvlas/veretino

* execute 'scripts/make_install.sh' [tested on Arch Linux]
* Or do it yourself:

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release
      make -j$(nproc)
      sudo make install