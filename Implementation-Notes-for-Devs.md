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

## Memory Limits for Applications on Windows*

https://software.intel.com/en-us/articles/memory-limits-applications-windows/