## via GDB (better with an IDE)
* [Code::Blocks](http://www.codeblocks.org) is officially supported.

## via Dr. Mingw (no need to convert the exe with debug info)
* See [Dr. Mingw](https://github.com/jrfonseca/drmingw) for details.

## via Windows PDB (more powerful but need to convert the exe with GDB info to PDB format first)
* Build/Download memcached debug binaries
* Convert the exe with GDB debug info to PDB using the [cv2pdb](https://github.com/rainers/cv2pdb) tool. **NOTE**: By default it will overwrite the source exe.

### Crash Analysis
* Enable Windows crash dump and use the generated PDB for symbol. See [Collecting User-Mode Dumps](https://docs.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps) and [WinDbg](https://www.microsoft.com/en-us/p/windbg-preview/9pgjgd53tn86?rtc=1&activetab=pivot:overviewtab).

### Runtime Analysis
* Microsoft's [Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) and [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) can be used. See below for the sample debugged memcached:
![Process Monitor](https://lh3.googleusercontent.com/xK155jCYeybw3wBlxUaffwbuBLOnwKR2993LI5XBnrrFKyBKaIlihn99zieHR2oIEo43uH29fhDURGVqNoQzTzU46WXviEIj7sXAs9CdH3j09eeWh0VrTPHE8fIWGoIUvySYkCYdGwwqrLV9flyXcLHj9DHByP5SROhxA0k19f6Qjkt67jClq0IM2qCGEyVrIDlywUh6Nj0JeBiVdX1YVz_vD_jlUTpMahpy8O7Hxn9UK8ugO04RMMsqD0yxzrYevb-1MZ4y7UeVYLNerGM3-oTggHemErtEr3C7bQ4pIQbzXeDCY8cCXguYBgEqialZakui1I3N2AneXTToF5GVY2jdlvgKMuJ2pJttKFi00MhjEL46hBvTXBEh0WN0f8TVEOuVwRPwwemKu5h7Zw9MnSD2ZoQ6ncZAZHigCOOexpG4MRCjWHD6mVe5MJvlNfk5fLW_NzLLzfIg5muKY55haYNaPpb93fVlozoq11S8O2x1LzgK9WRMfYccZOZV-MDIUJw1H9xZCLQP7NcygSsvMMl6Gycd6xMtntBh-4U5ffSTNQzfUkjanL3Au1V9bGbSUHkFGZjLnX75Mu1GBrOSAxMNiQIfDvC6-J2BjzMIYtKQ75Y2Abvd5uMBAU1ZrGvYI3F9gBnP7eogACitEXoFoWrT43zljZnzsknkoVTrB7J1cMSzSobZbSF_Atk=w1073-h653-no)

![Process Explorer](https://lh3.googleusercontent.com/mRS211rRhAeLVmEX2s5qA5UjPw_gMooQFxnK6QJlbRGOKon8YJJ4hDcUogpiWRm4JEREEzGim5NzPMirN2M_98xM2QEeXbOTFUQnRc79akGVcMsc-YIDdSZ4x6ZWD2Y_KN-DK-SvZ4u0astog2zy2LMuth457c82bKrl22dyOsG_-QEuJ6G8yiNXdHdi7usAZuF1C_bLL3g0mRJlb2UIbsYtshl-35t_FebrmN2En0iEopI11b37g6W8JN9tlXCYBd13dIMmq1Wyxl4xBYJicddn0Fd7CZO0bUYPbDtj2Hb271MvWySpFyQSPNjtuZCB7kx6qVOin6ntP9hMqsszLeBjf2cE2ao6exft5M1yOom7dmyCBMkTDn9xBZEuAuhKAn4WsFKIW4qIUgfgIyBneXEdjE7-NiheCNOqVY3TArzIW4QfyuKPU2O1Q2xlmXY6vHQs6srxjRu2l7QgJ7MYxMU2Z62fSMhFESFwrQx7vJ89QgRzZ0rA8qtMGD7XAyi3znSzJUYB9FlufWtzcuCVjtKB34gsSuQjlmEnbcfgSUhWoDxKsGDG6qFdLIazUDYqLIvIuNx8bwpDUlhTs4Sx_Ox3AYfDcAQUeJEv-pi9O0GCGqKWoI1i5e6iJazldIq3KQZD36f3BTsfCfW50UTaohfHEOa0yG_MKGMAr7Rdbe4bOrjKojD4-0OjeEQ=w1002-h653-no)