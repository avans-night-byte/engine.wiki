1. [Installeer MinGW](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download).
2. Kies de juiste settings:

![](https://media.discordapp.net/attachments/751486676781760572/755825829761646592/unknown.png)

3. Zorg ervoor dat je de bin uit de installatie folder in de environment variables toevoegd.

![](https://media.discordapp.net/attachments/751486676781760572/755826542801715350/unknown.png)

4. [Installeer CMake](https://cmake.org/download/)
5. Clone de repo met `git clone git@github.com:avans-night-byte/avans-engine.git`
6. Pull de submodules met `git submodule update --init --recursive --remote`

7. ~~Change directory naar Box2D submodule folder via de CMD/Powershell als admin mode en voer de volgende commands uit:~~
* ~~mkdir build~~
* ~~cd build~~
* ~~cmake -DBOX2D_BUILD_DOCS=ON .. ~~
* ~~cmake --build . ~~
* ~~cmake --build . --target INSTALL~~

8. Change Directory naar de root folder (waar CMakeList.txt staat ) en build het project met `cmake -S . -B ./build -G "MinGW Makefiles"`
9. Compileer vanuit de Makefile met `make` in de nieuwe `build` folder.
10. Run je executable in de `bin` folder met `./Programma.exe`