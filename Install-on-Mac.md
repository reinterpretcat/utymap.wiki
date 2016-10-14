### Install cmake
Download cmake from https://cmake.org/download/ and choose the Mac version.

### Install boost
0. I installed homebrew (http://brew.sh) to install boost.
1. Run the following command for installing boost:

`brew install boost `

As result boost will be installed at _/usr/local/Cellar/boost/1.62.0_ and this should be your boost home (please note, version can be different).

### Build Core library
1. Open cmake to generate the project file for Xcode. 
2. Use Xcode to  open and compile the project sources as dynamic library. 
3. Change the name to UtyMap.Shared.bundle (default name is libUtyMap.Shared.dylib) 
4. Copy it to unity/Assets/Plugins folder.

**Notice** that you should configure the Architecture to Standard Architecture(x386 x86_64) in Xcode.

### Build Unity library
1. Use the Mono to open the Utymap.Unity project 
2. Compile it and copy all the dlls to the unity/Assets/Plugins folder.

Then the demo unity project should work.

**NOTE** Instructions are provided by [realwindz](https://github.com/realwindz)