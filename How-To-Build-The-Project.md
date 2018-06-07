Supported compilers are Clang, GCC, MVSC with C++11 support and above.

### Dependencies

1. [CMake](https://cmake.org)
2. [Conan](https://conan.io)
   - [Poco](https://pocoproject.org)

In order to build the project use the appropriate `build-` or `cmakegen-` script from the [scripts](https://github.com/SMelanko/PocoHttpWebServer/tree/master/scripts) directory depending on your compiler and architecture, for example

Linux:
``` bash
cd $PROJECT_DIR/scripts
chmod +x build-gcc-x64-release
./build-gcc-x64-release
```

macOS:
``` bash
cd $PROJECT_DIR/scripts
chmod +x build-clang-x64-release
./build-clang-x64-release
```

Windows:
``` bash
cd %PROJECT_DIR%/scripts
./build-msvc14-x64-release.cmd
```

In case these instructions don't work for you, please look at the travis build script might help.