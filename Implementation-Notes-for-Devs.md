## Implementation Notes for Devs

* Since the ideal target of this project is to be merged upstream, the codes are carefully written not to cause major merge conflicts with the base code. Header inclusions are not modified but instead redirected to local headers with the same name (e.g. **signal.h**). The local header files then include the real files if necessary using **#include_next**. This means that the codes to be built for non-Windows target are virtually same as the original because all new/modified codes are protected with macros (e.g. **DISABLE_UNIX_SOCKET**).
* **-pedantic** build option is intentionally disabled for Windows target to allow the use of **#include_next (#include_next is a GCC extension)**. This is just okay unless other method will be used in porting without much code changes with base code's header inclusions (e.g. adding #ifdefs/#ifndefs, moving includes). mingw folder has no build warnings even with **-Wall** and **-Wextra** options enabled and even using a **C++(g++)** compiler as long as **-pedantic** is disabled.
* __*pipe*__ is implementated as libevent's __*evutil_socketpair*__ because Windows' anonymous pipes won't work with libevent which is used in memcached.
* *Reading/writing* from/to __*pipe*__ **MUST** use __*pipe_read/pipe_write*__ instead of __*read/write*__, otherwise runtime/logic error occurs. In non-Windows build, it's just __*read/write*__.
* *Reading/writing* from/to **socket** **MUST** use __*sock_read/sock_write*__ instead of __*read/write*__, otherwise runtime/logic error occurs. In non-Windows build, it's just __*read/write*__.
* *Closing* **socket** **MUST** use __*sock_close*__ instead of __*close*__, otherwise runtime/logic error occurs. In non-Windows build, it's just __*close*__.
* In dealing with **TLS**, WinSSL_* APIs (e.g. **WinSSL_accept**) **MUST** be used. It just directly calls OpenSSL/BoringSSL APIs counterparts with the setting of errno after the call in case of error. In Windows, OpenSSL/BoringSSL does not automatically set the errno (e.g. **EWOULDBLOCK**) since Windows has its own **WSAGetLastError**. **BUT**, memcached is using the errno (e.g. to retry read).
* Since no __*fork*__ in Windows, **-d/daemon** is implemented as running the same command line in background and **MEMCACHE_DAEMON_ENV** is set so that child/background/daemon process won't repeat the sequence. Main memcached process exits immediately after processing the **-d** option. User can use Windows' service manager as alternative.
* Most importanly, **socket fds** **CAN'T** be directly used as **conns index** in Windows! Socket fd value can even start beyond **1000**! __*conn_list*__ handles this.
* If needs more details regarding Windows-specific changes/implementation, **mingw/src/*** files have header comments for reference.

## Memory Limits for Applications on Windows

### 32-bit

* Static data - 2GB
* Dynamic data - 2GB
* Stack data - 1GB (the stack size is set by the linker, the default is 1MB.  This can be increased using the Linker property System > Stack Reserve Size)

* Note that on 32-bit Windows, the sum of all types of data must be 2GB or less.  The practical limit is about 1.75GB due to space used by Windows itself

### 64-bit

* Static data - 2GB
* Dynamic data - 8TB
* Stack data - 1GB (the stack size is set by the linker, the default is 1MB.  This can be increased using the Linker property System > Stack Reserve Size)

* Note that the limit on static and stack data is the same in both 32-bit and 64-bit variants.  This is due to the format of the Windows Portable Executable (PE) file type, which is used to describe EXEs and DLLs as laid out by the linker. It has 32-bit fields for image section offsets and lengths and was not extended for 64-bit variants of Windows. As on 32-bit Windows, static data and stack share the same first 2GB of address space.

Ref: https://software.intel.com/en-us/articles/memory-limits-applications-windows/