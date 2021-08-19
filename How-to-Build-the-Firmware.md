First, be sure you have the right ARM compiler installed on your machine, the [pico-sdk](https://github.com/raspberrypi/pico-sdk) on your system, and the PICO\_SDK\_PATH environment variable set (or you can simply put the pico-sdk as a sibling of [PicoVireo](https://github.com/PicoG/PicoVireo) repo).

From inside the PicoVireo project root folder, execute the following commands:

```shellsession
# delete any existing build output
rm -rf platform/rp2040/build

# (re)create the build output folder
mkdir platform/rp2040/build

# change directories into the build folder
cd platform/rp2040/build

# execute cmake to create the required makefiles
cmake ..

# execute make to start the build
make
```

If the build is successful, the PicoVireo firmware UF2 file will be created here:

```shellsession
platform/rp2040/build/vireo.uf2
```