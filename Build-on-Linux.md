Library is tested with gcc-4.9 and clang-3.7 on Ubuntu 16.04/12.04. If you have some issues, you may check .travis.yml file for details.
<h5> 1. Install dependencies:</h5>

``` bash
#update repositories: you may skip this step
git clone https://github.com/reinterpretcat/utymap.git
sudo -E apt-add-repository -y "ppa:kalakris/cmake"
sudo -E apt-add-repository -y "ppa:george-edison55/precise-backports"
sudo -E apt-add-repository -y "ppa:ubuntu-toolchain-r/test"
sudo -E apt-add-repository -y "ppa:boost-latest/ppa"
sudo -E apt-get -yq update
#install
sudo -E apt-get -yq --no-install-suggests --no-install-recommends --force-yes
install cmake cmake-data zlib1g-dev libprotobuf-dev protobuf-compiler
libboost1.55-all-dev gcc-4.9 g++-4.9
```

<h5>2. Build core library:</h5>

``` bash
# ensure that correct compiler is selected
if [ "$CXX" = "g++" ]; then export CXX="g++-4.9" CC="gcc-4.9"; fi
cd core
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```
<h5>3. Copy core library into Unity3d plugin folder: </h5>

``` bash
cp shared/libUtyMap.Shared.so ../../unity/Assets/Plugins/libUtyMap.Shared.so

```

<h5>4. Build and copy Unity library to demo's Plugins folder: </h5>

``` bash
xbuild /p:Configuration=Release UtyMap.Unity.sln
cp UtyMap.Unity/bin/Release/UtyMap.Unity.dll ../../unity/Assets/Plugins/
```

<h5>5. Import Unity3d project from demo folder using Unity Editor. </h5>
If you linked dependencies (protobuf/zlib) dynamically ensure that they are accessible by Unity3D.