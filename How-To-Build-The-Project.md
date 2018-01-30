Supported compilers are Clang, GCC, MVSC with C++11 support and above.

### Dependencies

1. [CMake](https://cmake.org)
2. [Conan](https://conan.io)
   - [Poco](https://pocoproject.org)

In order to build the project use the appropriate `build-` or `cmakegen-` script from the [scripts](https://github.com/SMelanko/PocoHttpWebServer/tree/master/scripts) directory depending on your compiler and architecture, for example

Linux:
```
# cd $PROJECT_DIR/scripts
# chmod +x build-gcc-x64-release.sh
# ./build-gcc-x64-release.sh
```

macOS:
```
# cd $PROJECT_DIR/scripts
# chmod +x build-clang-x64-release.sh
# ./build-clang-x64-release.sh
```

Windows:
```
# cd %PROJECT_DIR%/scripts
# ./build-msvc14-x64-release.cmd
```