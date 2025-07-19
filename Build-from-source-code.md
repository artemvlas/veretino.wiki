### Dependencies
Arch/Manjaro
```
sudo pacman -S base-devel cmake
```

Ubuntu:
```
sudo apt install build-essential cmake qtbase5-dev libqt5svg5-dev
```

### Build
* Download and extract the source code or type in the terminal:

      git clone --recursive https://github.com/artemvlas/veretino

* execute 'scripts/make_install.sh' [tested on Arch Linux]
* Or do it yourself:

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release
      make -j$(nproc)

      [optional] sudo make install