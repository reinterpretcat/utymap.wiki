### Install on Mac
Tested on 10.11.6

	# get the repository
	git clone https://github.com/reinterpretcat/utymap.git
	cd utymap

	# install the required dependencies (get from http://brew.sh if you don't already have it)
	brew install cmake boost protobuf

	# set up a clean build directory
	mkdir code/build
	cd core/build

	# in ./core/build use cmake to generate an .xcodeproj file
	cmake -G Xcode ..

	# in ./core/build use xcode's command line to build the dylib
	xcodebuild -project UtyMap.xcodeproj -target ALL_BUILD -configuration Release

	# change the libUtyMap.Shared.dylib  to UtyMap.Shared.bundle and more to the project folder
	cp shared/Release/libUtyMap.Shared.dylib ../../unity/demo/Assets/Plugins/UtyMap.Shared.bundle

	# switch te the unity/library directory
	cd ../../unity/library/

	# build with mono's xbuild
	xbuild /p:Configuration=Release UtyMap.Unity.sln

	# copy all the Uty dll files
	cp UtyMap.Unity/bin/Release/Uty*.dll ../../unity/demo/Assets/Plugins/

**NOTE** Instructions are provided by [RMKD](https://github.com/RMKD)