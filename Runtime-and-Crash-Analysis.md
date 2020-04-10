## via GDB (better with an IDE)
* [Code::Blocks](http://www.codeblocks.org) is officially supported. See below for the sample debugged memcached at the time of crash:
![CodeBlocks Crash Analysis](https://jef.yt/memcached/files/CodeBlocks.png)

## via Dr. Mingw (IDE not needed)
* See [Dr. Mingw](https://github.com/jrfonseca/drmingw) for usage details. See below for the sample debugged memcached at the time of crash:
![Dr MinGW Crash Analysis](https://jef.yt/memcached/files/DrMinGW.png)

## via Windows PDB (more powerful but needs to convert the exe with GDB info to PDB format first)
* Build/Download memcached debug binaries
* Convert the exe with GDB debug info to PDB using the [cv2pdb](https://github.com/rainers/cv2pdb) tool. **NOTE**: By default it will overwrite the source exe.

### Crash Analysis
* Enable Windows crash dump and use the generated PDB for symbol. See [Collecting User-Mode Dumps](https://docs.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps) for the instruction and [Microsoft WinDbg](https://www.microsoft.com/en-us/p/windbg-preview/9pgjgd53tn86?rtc=1&activetab=pivot:overviewtab) tool for the free lightweight Visual Studio alternative. See below for the sample debugged memcached after crash:
![WinDbg](https://jef.yt/memcached/files/WinDbg.png)

### Runtime Analysis
* Microsoft's [Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) and [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) can be used. See below for the sample debugged memcached:
![Process Monitor](https://jef.yt/memcached/files/ProcMon.png)

![Process Explorer](https://jef.yt/memcached/files/ProcEx.png)