Welcome to the installation guide for XSUI on various platforms. Follow the platform-specific instructions below to set up XSUI in your project.

## macOS

### Prerequisites

- clone this repo using https://github.com/XFajk/XSUI-lib.git
- have CMake installed

### Installation

1. so when you clone the repo you have two options either add it to your projects external directory and then add it as a subdirectory using CMake or build it by it self
2. when you build it or add it as a subdirectory using CMake link to `libXSUIlib.a` or `libXSUIlib.dylib` then you also have to link to `SDL2` and other SDL backends like `SDL2_ttf` `SDL2_image` `SDL2_mixer` (link to image and mixer only if they have been added in the time of writing this guide they are not added) they are all shared libries

## Windows

### Prerequisites

- clone this repo using https://github.com/XFajk/XSUI-lib.git
- have CMake installed

### Installation

1. so when you clone the repo you have two options either add it to your projects external directory and then add it as a subdirectory using CMake or build it by it self
2. when you build it or add it as a subdirectory using CMake link to `XSUIlib.lib` or `XSUIlib.dll` then you also have to link to `SDL2` and other SDL backends like `SDL2_ttf` `SDL2_image` `SDL2_mixer` (link to image and mixer only if they have been added in the time of writing this guide they are not added) they are all shared libries
3. since the SDL libraries are shared and shared libraries on windows are not good to be pollite you have to copy them to the executables directory too

* Note:   
if you are using `mingw` as your compiler there is a issue where for some reason if you link to `XSUIlib.a` aka the static library it will give you a linking error so you will have to use the shared library for now when using `minngw`

## Linux

### Prerequisites

- clone this repo using https://github.com/XFajk/XSUI-lib.git
- have CMake installed

### Installation

1. so when you clone the repo you have two options either add it to your projects external directory and then add it as a subdirectory using CMake or build it by it self
2. when you build it or add it as a subdirectory using CMake link to `libXSUIlib.a` or `libXSUIlib.so` then you also have to link to `SDL2` and other SDL backends like `SDL2_ttf` `SDL2_image` `SDL2_mixer` (link to image and mixer only if they have been added in the time of writing this guide they are not added) they are all shared libries

Choose the instructions that match your platform and follow the provided steps to integrate XSUI into your project.

If you encounter any issues or have questions during the installation process, please refer to our [Issue Tracker](link-to-issue-tracker) for assistance.
