# Project Setup

## Windows 
1. [Installeer MinGW](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download).
2. Kies de juiste settings:

![](https://media.discordapp.net/attachments/751486676781760572/755825829761646592/unknown.png)

3. Zorg ervoor dat je de bin uit de installatie folder in de environment variables toevoegd.

![](https://media.discordapp.net/attachments/751486676781760572/755826542801715350/unknown.png)

4. Clone de repo met `git clone git@github.com:martijnmelchers/avans-engine.git`
5. Download de SDL submodule met `git submodule update --init --recursive`
6. Change directory naar Box2D submodule folder via de CMD/Powershell als admin mode en voer de volgende commands uit:
* mkdir build
* cd build
* cmake -DBOX2D_BUILD_DOCS=ON ..
* cmake --build .
* cmake --build . --target INSTALL
6. Change Directory naar Project Folder (waar CMakeList.txt staat ) en build het project met `cmake -S . -B ./build -G "MinGW Makefiles"`
7. Compileer vanuit de Makefile met `make` in de nieuwe `build` folder.
8. Run je executable in de `bin` folder met `./Programma.exe`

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