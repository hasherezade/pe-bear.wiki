# How to build on Linux

First, you need to install Qt5 or Qt5 development package appropriate for your distribution.

Then, clone the PE-bear repository with all the dependencies:

```sh
git clone --recursive https://github.com/hasherezade/pe-bear
```

Enter the repository:
```sh
cd pe-bear
```

There are 2 scripts inside: build_qt5.sh (to build with Qt5) and build_qt6.sh (to build with Qt6). I recommend you building with Qt6, but the choice is up to you, any will work, depending what you installed. Just run it:

```sh
./build_qt6.sh 
```

And wait for PE-bear to build.
