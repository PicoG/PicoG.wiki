First, be sure you have the right ARM compiler installed on your machine, the [pico-sdk](https://github.com/raspberrypi/pico-sdk) on your system, and the PICO\_SDK\_PATH environment variable set (or you can simply put the pico-sdk as a sibling of [PicoVireo](https://github.com/PicoG/PicoVireo) repo).

Shawn Hymel has a great blog post detailing these instructions for Windows users, with a few updates I've needed for newer releases of git and such listed below: [How to Set Up Raspberry Pi Pico C/C++ Toolchain on Windows with VS Code](https://shawnhymel.com/2096/how-to-set-up-raspberry-pi-pico-c-c-toolchain-on-windows-with-vs-code/)
1. When following the instruction to echo the make alias into the git bash terminal in VS Code I needed to specify the full path to mingw32-make.exe (alias make=/c/vsarm/mingw/mingw32/bin/mingw32-make.exe if following all the prescribed install locations). Alternatively you can use a windows command shell and specify paths with \ instead of /

For other OSes you can follow the instructions in the [Getting Started with C/C++ Guide from Raspberry Pi](https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf)

From inside the PicoVireo project root folder, execute the following commands:

```shellsession
# delete any existing build output
rm -rf platform/rp2040/build

# (re)create the build output folder
mkdir platform/rp2040/build

# change directories into the build folder
cd platform/rp2040/build

# execute cmake to create the required makefiles
cmake -G "MinGW Makefiles" ..

# execute make to start the build
make
```

If the build is successful, the PicoVireo firmware UF2 file will be created here:

```shellsession
platform/rp2040/build/picoG_rp2040_pico_#.#.#.uf2
```