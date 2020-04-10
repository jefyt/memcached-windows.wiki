## Debugging Notes for Devs

* Debugging with an IDE (e.g. **Code::Blocks IDE**) can make life easier especially step-tracing
* To easily debug daemon/testapp background processes, just define **UNISTD_API_LOG** in __*mingw/src/mingw_unistd.c*__. This will create new console for every process created.
* To use syslog logging especially for multi-process/daemon debugging, just define **MINGW_USE_SYSLOG** in __*mingw/include/mingw_logger.h*__. Any Windows-based syslog server can be used as viewer.