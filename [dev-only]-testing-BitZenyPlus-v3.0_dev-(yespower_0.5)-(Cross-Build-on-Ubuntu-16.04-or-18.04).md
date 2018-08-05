# Preparation

```
$ sudo apt install build-essential libtool autotools-dev automake pkg-config bsdmainutils curl git g++-mingw-w64-x86-64
$ sudo update-alternatives --set x86_64-w64-mingw32-g++ /usr/bin/x86_64-w64-mingw32-g++-posix
```

# Cross-Build

```
$ git clone -b feature/yespower-0.5 https://github.com/bitzenyPlus/BitZenyPlus.git
$ cd BitZenyPlus/depends
$ make HOST=x86_64-w64-mingw32 -j`cat /proc/cpuinfo | grep -P ^processor | wc -l`
$ cd ..
$ ./autogen.sh
$ CONFIG_SITE=$PWD/depends/x86_64-w64-mingw32/share/config.site ./configure
$ make -j`cat /proc/cpuinfo | grep -P ^processor | wc -l`
```