# Generic Build Instructions

## Setup

To build CPP-DateTime-library, you need to tell your build
system where to find its headers and source files. The exact way to do it
depends on which build system you use, and is usually straightforward.

## Build with CMake

![CMake](https://img.shields.io/badge/CMake-Required-721412?logo=cmake&logoColor=white&labelColor=721412)<br/>
CPP-DateTime-library comes with a CMake build script ([CMakeLists.txt](https://github.com/jeremydumais/CPP-DateTime-library/blob/master/CMakeLists.txt))
that can be used on a wide range of platforms ("C" stands for cross-platform.).
If you don't have CMake installed already, you can download it for free from
<http://www.cmake.org/>.

CMake works by generating native makefiles or build projects that can be used in
the compiler environment of your choice. You can either build CPP-DateTime-library as a
standalone project or it can be incorporated into an existing CMake build for
another project.

<br/>

## Platform-specific build instructions
<br/>

![Linux](https://img.shields.io/badge/OS-Linux-yellow?logo=linux)<br/>
[Build the CPP-DateTime-library on Linux](https://github.com/jeremydumais/CPP-DateTime-library/wiki/[Linux]%20Build-the-CPP-DateTime-library)

![Windows](https://img.shields.io/badge/OS-Windows-blue?logo=windows)<br/>
[Build the CPP-DateTime-library on Windows](https://github.com/jeremydumais/CPP-DateTime-library/wiki/[Windows]%20Build-the-CPP-DateTime-library)

![macOS](https://img.shields.io/badge/OS-macOS-lightgrey?logo=apple)<br/>
[Build the CPP-DateTime-library on macOS](https://github.com/jeremydumais/CPP-DateTime-library/wiki/[macOS]%20Build-the-CPP-DateTime-library)

