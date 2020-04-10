## via Dr. Mingw (no need to convert the exe with debug info)
* See [Dr. Mingw](https://github.com/jrfonseca/drmingw) for details.

## via Windows crash dump (needs to convert the exe with debug info to PDB)
* Build/Download debug binaries
* Convert the exe with GDB debug info to PDB using the [cv2pdb](https://github.com/rainers/cv2pdb) tool. **NOTE**: By default it will overwrite the source exe.
* Enable Windows crash dump and use the generated PDB for symbol. See https://support.microsoft.com/en-us/help/315263/how-to-read-the-small-memory-dump-file-that-is-created-by-windows-if-a as example.
* Microsoft's [Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) can also be used especially runtime analysis.