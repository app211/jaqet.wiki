### MediaInfo

#####  On Windows 
Generate MediaInfo.lib from DLLs ([Cf.](http://www.stats.uwo.ca/faculty/murdoch/software/compilingDLLs/existingDLL.html))
[pexports.exe](http://sourceforge.net/projects/mingw/files/MinGW/Extension/pexports/) XXXX\MediaInfo.dll > MediaInfo.def
Dlltool -D MediaInfo.dll -d MediaInfo.def -l MediaInfo.lib

#####  Ubuntu

sudo apt-get install libmediainfo-dev

### zlib

#####  Build zlib on Windows

 C:\Tools\zlib\zlib-1.2.8> set PATH=C:\MinGW\bin;%PATH%  
 C:\Tools\zlib\zlib-1.2.8> C:\MinGW\bin\mingw32-make.exe -fwin32/Makefile.gcc

#####  Ubuntu

 sudo apt-get install zlib1g-dev