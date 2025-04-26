# How to build on Linux

#### 1. Install Qt development package and QMake

First, you need to install Qt5 or Qt6 development package appropriate for your distribution.

For example, to build with Qt5 on Ubuntu, you need to install `qtbase5-dev` and `qt5-qmake` first. To build with Qt6, you need: `qt6-base-dev` and `qmake6`.


#### 2. Clone the code

Then, clone the PE-bear repository with all the dependencies:

```sh
git clone --recursive https://github.com/hasherezade/pe-bear
```

#### 3. Checkout the latest release

The main branch of the repository includes the latest changes. But this version may be unstable. It is recommended to check out the latest stable release, that passed quality testing.

Find the tag corresponding to the latest release, and check it out in the repository. Example:

```
git checkout tags/v0.7.1
```

Make sure that the versions of all submodules correspond to the version of PE-bear. Update them by:

```
git submodule update --recursive --checkout
```

#### 4. Build the code

Enter the repository:
```sh
cd pe-bear
```

There are 2 scripts inside: build_qt5.sh (to build with Qt5) and build_qt6.sh (to build with Qt6). I recommend you building with Qt6, but the choice is up to you, any will work, depending what you installed. Just run it:

```sh
./build_qt6.sh 
```

And wait for PE-bear to build.
If everything went fine, the build will end with:

```sh
[...]
[100%] Linking CXX executable PE-bear
[100%] Built target PE-bear
Install the project...
-- Install configuration: ""
-- Installing: [code parent dir path]/pe-bear/build_qt6/bin/PE-bear
-- Installing: [code parent dir path]/pe-bear/build_qt6/share/pixmaps/net.hasherezade.pe-bear.png
-- Installing: [code parent dir path]/pe-bear/build_qt6/share/applications/net.hasherezade.pe-bear.desktop
-- Installing: [code parent dir path]/pe-bear/build_qt6/share/metainfo/net.hasherezade.pe-bear.metainfo.xml
[  7%] Built target capstone
[ 19%] Built target bearparser
[ 21%] Built target libdisasm
[ 22%] Built target sig_finder
[100%] Built target PE-bear
```
The PE-bear binary is in the `bin` directory inside the build output path.
