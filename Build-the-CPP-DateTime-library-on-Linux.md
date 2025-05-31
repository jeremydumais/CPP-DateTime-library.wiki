# Build the CPP-DateTime-library on Linux

## 1 - Getting the CPP-DateTime-Library source code

Navigate to the folder where you want the solution to be and then enter the
following command:

```bash
git clone https://github.com/jeremydumais/CPP-DateTime-library.git
```

## 2 - Preparing the build folder

When building CPP-DateTime-library as a standalone project, the typical
workflow starts with:

```bash
cd CPP-DateTime-library
mkdir build
cd build
```

## 3 - Configuration and generation

The next step is to configure and generate project files. Enter one of the
following command depending on the version and the mode you want:

### Release mode

```bash
cmake ..
```

### Debug mode

```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
```

### Static library

By default, the library is build as dynamic Windows and as static on other
systems.

If you want to force the build of the library as **static** you need to turn off the CMake flag
BUILD_SHARED_LIBS.

```bash
cmake -DBUILD_SHARED_LIBS=OFF ..
```

If you want to force it as **dynamic**, you need to turn on the CMake flag
BUILD_SHARED_LIBS

```bash
cmake -DBUILD_SHARED_LIBS=ON ..
```

### Including unit tests

The library unit tests will not be built by default. To include them just add
the BUILD_TESTING=ON to the configure command.

```bash
cmake -DBUILD_TESTING=ON ..
```

## 4 - Building the library

### Release mode

```bash
cmake --build . --config Release
```

### Debug mode

```bash
cmake --build . --config Debug
```

The resulting library libdatetime.a (or .so if dynamic) should be created in
that current folder (build).

## 5 - Installing the library

From the build folder run the following command :

```bash
sudo make install
```

The next step is to consume the library from your own solution.
Follow this guide to for more information:
[How to consume the CPP-DateTime-Library in your application](https://github.com/jeremydumais/CPP-DateTime-library/wiki/How-to-consume-the-DateTime-client-library-in-your-application.md)


If you want to uninstall the library, simply run the following command:

```bash
sudo make uninstall
```

