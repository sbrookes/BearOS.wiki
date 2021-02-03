First, run `./mkbuild` in the top level directory. This will compile newlib and make a build directory in your top level directory. Note from the newlib build readme: 

```
1) Note that the configure script will look for the $TARGET-gcc as the
compiler.  Therefore you must ensure that there is a link from gcc to
the $TARGET-gcc, The same applies to the linker and the archiving
tool.  e.g.

sudo ln -s /usr/bin/gcc /usr/bin/x86_64-pc-elf-gcc
sudo ln -s /usr/bin/cc /usr/bin/x86_64-pc-elf-cc
sudo ln -s /usr/bin/ar /usr/bin/x86_64-pc-elf-ar
sudo ln -s /usr/bin/ld /usr/bin/x86_64-pc--elfld
sudo ln -s /usr/bin/ranlib /usr/bin/x86_64-pc-elf-ranlib
```

The other steps from that readme are dealt with automatically by the `mkbuild` script.

Once you have a `build.x86_64` directory in the top level, you are ready to try to build Bear. Change into that directory and execute `./mkall -h` to see all of the build options. You'll probably want to start with `./mkall -s` for standalone mode. Note the build flags being used by cross-referencing `build_flags.txt` with the top level `CMakeLists.txt`. 

One issue you may face is that the standard include files for your GCC instance are hardcoded into the top level `CMakeLists.txt` file. You may need to edit the `GCC_INCLUDE_DIR` variable to be the top level directory output by a command like `gcc -E -Wp,-v -`. 

Finally, the build scripts use loop devices to build a bootable disk image. These loop devices are hardcoded in `tools/fdisk/partition.sh.standalone` and `tools/fdisk/Makefile`. Make sure that they do not override in-use loop devices on your system. Currently they are hard-coded to `loop8` and `loop9`.