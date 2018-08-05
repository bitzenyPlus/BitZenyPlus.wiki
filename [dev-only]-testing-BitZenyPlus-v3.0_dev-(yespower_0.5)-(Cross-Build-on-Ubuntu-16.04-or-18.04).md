# Preparation

```
$ sudo apt install language-pack-ja
$ sudo update-locale LANG=ja_JP.UTF-8

$ sudo apt update
$ sudo apt upgrade
$ sudo apt install build-essential libtool autotools-dev automake pkg-config bsdmainutils
$ sudo apt install curl git
$ sudo apt install g++-mingw-w64-x86-64
$ sudo update-alternatives --config x86_64-w64-mingw32-g++ ( <=== select 'x86_64-w64-mingw32-g++-posix')
```

# Cross-Build

```
$ git clone https://github.com/bitzenyPlus/BitZenyPlus.git

$ cd BitZenyPlus
$ git checkout feature/yespower-0.5

$ cd depends
$ make HOST=x86_64-w64-mingw32 -j2 ( <=== '-j2' : 2 core cpu)

$ cd ..
$ ./autogen.sh
$ CONFIG_SITE=$PWD/depends/x86_64-w64-mingw32/share/config.site ./configure
$ make -j2 ( <=== '-j2' : 2 core cpu)
```