## via GDB (better with an IDE)
* [Code::Blocks](http://www.codeblocks.org) is officially supported.

## via Dr. Mingw (no need to convert the exe with debug info)
* See [Dr. Mingw](https://github.com/jrfonseca/drmingw) for details.

## via Windows PDB (more powerful but need to convert the exe with GDB info to PDB format first)
* Build/Download memcached debug binaries
* Convert the exe with GDB debug info to PDB using the [cv2pdb](https://github.com/rainers/cv2pdb) tool. **NOTE**: By default it will overwrite the source exe.
* Enable Windows crash dump and use the generated PDB for symbol. See https://support.microsoft.com/en-us/help/315263/how-to-read-the-small-memory-dump-file-that-is-created-by-windows-if-a as example.
* Microsoft's [Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) and [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) can also be used especially runtime analysis. See below for the sample debugged memcached:
<iframe src="https://drive.google.com/file/d/1rJK6P26uxa4SwQVMx2fVuVDXg4a-lUrw/preview" width="640" height="480"></iframe>