### Generate MediaInfo.lib from DLLs ([Cf.](http://www.stats.uwo.ca/faculty/murdoch/software/compilingDLLs/existingDLL.html))

[pexports.exe](http://sourceforge.net/projects/mingw/files/MinGW/Extension/pexports/) XXXX\MediaInfo.dll > MediaInfo.def

dlltool -D MediaInfo.dll -d MediaInfo.def -l MediaInfo.lib

sudo apt-get install libmediainfo-dev