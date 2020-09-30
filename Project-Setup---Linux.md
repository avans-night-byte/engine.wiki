## Linux 
1. Installeer GCC/G++
2. Clone de repo met `git clone git@github.com:martijnmelchers/avans-engine.git`
3. Download de SDL & Box2D submodules met `git submodule update --init --recursive`
4. Voer onderstaande commandos uit:
* mkdir build
* cd build
* cmake -DBOX2D_BUILD_DOCS=ON ..
* sudo make install
* sudo cmake -DCMAKE_INSTALL_PREFIX=/usr/local -P cmake_install.cmake 
* cd ../.. (Folder met CMakeList.txt)
5. Maak je local Makefile met `cmake -S . -B ./build`
6. Compileer vanuit de Makefile met `make` in de nieuwe `build` folder.
7. Run de executable in de `bin` folder met `./Programma`