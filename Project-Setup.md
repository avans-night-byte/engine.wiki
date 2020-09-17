# Project Setup

## Windows 
1. [Installeer MinGW](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download).
2. Kies de juiste settings:

![](https://media.discordapp.net/attachments/751486676781760572/755825829761646592/unknown.png)

3. Zorg ervoor dat je de bin uit de installatie folder in de environment variables toevoegd.

![](https://media.discordapp.net/attachments/751486676781760572/755826542801715350/unknown.png)

2. Clone de repo met `git clone git@github.com:martijnmelchers/avans-engine.git`
3. Maak je local Makefile met `cmake -S . -B ./build -G "MinGW Makefiles"`
4. Compileer vanuit de Makefile met `make` 
5. Run je executable met `./Programma.exe`

## Linux 
1. Installeer GCC/G++
2. Clone de repo met `git clone git@github.com:martijnmelchers/avans-engine.git`
3. Maak je local Makefile met `cmake .`
4. Compileer vanuit de Makefile met `make` 
5. Run de executable program met `./Programma`