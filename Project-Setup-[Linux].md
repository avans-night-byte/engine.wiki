## Linux 
1. Installeer GCC/G++, make, cmake en git.
2. Clone de repo met `git clone git@github.com:martijnmelchers/avans-engine.git`
3. Download de submodules met `git submodule update --init --recursive --remote`
4. Maak je local Makefile met `cmake -S . -B ./build`
5. Compileer vanuit de Makefile met `make` in de nieuwe `build` folder.
6. Run de executable in de `bin` folder met `./Programma`