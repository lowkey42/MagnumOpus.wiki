![Windows 8 Image](http://winblog.blob.core.windows.net/win/sites/2/2012/02/1537.Win8Logo_5F00_01_5F00_008485DD.jpg)

<table>
  <tr>
    <td><strong>Content Overview:</strong></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#basics">#Basics</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#sdl">#SDL</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#glew">#GLEW</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#zlib-x64">#ZLIB x64</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#environment-variables">#Env. Variables</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#git-config">#Git Config</a></td>
  </tr><tr>
    <td><a href="https://github.com/lowkey42/magnumOpus/wiki/Win8%3A-GLEW-%7C-SDL-%7C-TDM-GCC-Mingw64-Installation#using-win-askpass">#win-askpass</a></td>
  </tr>
</table>

## Basics
1.	download and install [TDM GCC Mingw64](http://tdm-gcc.tdragon.net/download)
  1. add \TDM\bin to PATH
2.	download and install [QtCreator](http://www.qt.io/download-open-source/) (_Qt Creator 3.* for Windows_)
3.      download and install [CMake](http://www.cmake.org/download/)
4.	download and install [Git](http://git-scm.com/downloads)
5.	download [GLEW](http://glew.sourceforge.net/)(tarball)
6.	download and unzip [SDL2](https://www.libsdl.org/)
7.      download and install [MSYS](http://www.mingw.org/wiki/msys)
8.      download and unzip [ZLIBx64](http://sourceforge.net/projects/mingw-w64/files/External%20binary%20packages%20(Win64%20hosted)/Binaries%20(64-bit))

## SDL
9.	copy _\SDL*\x86_64-w64-mingw32\include_ to _\TDM\include_
10.	copy _\SDL^\x86_64-w64-mingw32\bin\SDL*.dll_ to _\TDM\bin_
11.	copy _\SDL2*\x86_64-w64-mingw32\lib_ to _\TDM\lib_
12.	acquire fixed _sdl_platform.h_ via web and override the original file

## GLEW
13.	run MSYS Tool which has been previously downloaded
14.	change directory where you downloaded glew*.tar.gz to
15.	run the following commands:
  1.    tar -xf glew*.tgz
  2.    cd glew*
  3.	export SYSTEM=mingw
  4.	export GLEW_DEST=/\<target directory\>
  5.	make all
  6.	make install

16.	copy _\<target directory\>subfolders_ content into corresponding TDM subfolders

## ZLIB x64
17.	copy _\zlib\bin to _\TDM\bin_
18.	copy _\zlib\bin to _\Git\bin_
19.	copy _\zlib\include_ to _\TDM\include_
20.	copy _\zlib\lib_ to _\TDM\lib_

## Environment variables
21.     add _\<directory\>\TDM\include_ to PATH
22.	add _\<directory\>\Git\bin_ to PATH
23.     add CMAKE with value _\<directory\>\TDM\bin_
24.	add SDL2 with value _\<directory\>\TDM\bin_
25.	add GLEW_INCLUDE_DIR with value _\<directory\>\TDM\include\GL_


## Git config
26.	git config --global push.default simple


<br/>
## Using win-askpass

If you want to use QtCreators integrated git-module you have to download a graphical interface
to communicate with to transfer Username and password. Best choice at this time is [win-askpass](http://sourceforge.net/projects/winsshaskpass/).

Install it anywhere you want to. A copy of [VCL50.BPL](http://www.opendll.com/index.php?file-download=vcl50.bpl&arch=32bit&version=5.0.6.18) is needed in the same folder.

To use this tool with QtCreator follow these menu instructions:

1.  extras
2.  settings
3.  version control
4.  common
5.  set path to the tool at the bottom of the screen
