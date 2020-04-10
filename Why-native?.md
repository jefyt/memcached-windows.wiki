### **Short Answer**: Energy efficiency

### **Long Answer**: ...

## Advantages of native (Based on testing)
1. [CPU usage](https://github.com/jefyt/memcached-windows/wiki/Why-native%3F#cpu-usage)
2. [Speed/Throughput/Latency](https://github.com/jefyt/memcached-windows/wiki/Why-native%3F#speedthroughputlatency-average)
3. [RAM footprint](https://github.com/jefyt/memcached-windows/wiki/Why-native%3F#ram-footprint) (Won't matter much)
4. [Disk footprint](https://github.com/jefyt/memcached-windows/wiki/Why-native%3F#disk-footprint) (Won't matter much)

## Test Environment
<table>
  <tr>
    <th>Config</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Server Machine</td>
    <td>Windows 10 Laptop</td>
  </tr>
  <tr>
    <td>Client Machine</td>
    <td>VirtualBox with Ubuntu 19.10</td>
  </tr>
  <tr>
    <td>Network Connection</td>
    <td>VirtualBox Host-only</td>
  </tr>
  <tr>
    <td>Native memcached</td>
    <td><a href="https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip">memcached-1.6.3-win64-mingw.zip</a></td>
  </tr>
  <tr>
    <td>Cygwin memcached</td>
    <td><a href="https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe">memcached-tls.exe</a> (v1.6.3)</td>
  </tr>
  <tr>
    <td>Run args</td>
    <td>-p only for the diff ports used</td>
  </tr>
  <tr>
    <td>Benchmark Tool</td>
    <td><a href="https://github.com/RedisLabs/memtier_benchmark">memtier_benchmark</a></td>
  </tr>
  <tr>
    <td>Test Duration</td>
    <td>1580 secs (~26 mins)</td>
  </tr>
</table>

## Test Steps
* Run [memcached-cygwin](https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe) and [memcached-mingw](https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip) at the same time and in parallel (of course diff ports).
* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool to see the RAM and CPU usage of the 2 programs while no connection yet and exit the tool.
![Before Test](https://lh3.googleusercontent.com/Z5CSXe6AFJgINy0asJtNMVv8zVzWp5vmFIN4ZNEA9oI6XaeVFI3MrqR9X-Td2RU6l10GkWqnemF_OL9IOTyOmYJyrTZfiWzt4bfXkk01dQX5pMkn1URXUAO2m1N4y8HTkcfIXfF9lRwEXAMCAADxaGYZmRcAUebcQ6KnvEyCF1NpzE1Lx_MH-yw-59z6ugfsxvOwPOi_7gdovqmNK4JusAjfqgMfr85ZJiRjSVHl_lBRjXcvSz4SMoB9LQjIN9CETn9bLOFVSesJwJDl7EVqYFUJb1qbaRKahYCDEGWR2-nRdCxh-4qpiTMMJGiYJIO71rggzFxj9gdjfY2dsD3Cw_-VovXnc0ZyUyQPrJ7D3tZ-LnuIdG0F8AUx1Bkkbz8Oc0c4oyZCn11dceR9dUqlzW1d_7lwdx5nWQpay_EvyvZcoWnyQ8JdG3ZgI6CMFYR34JUqU21fB-MzUcf0igI3YO45G35Pz3O7ZKHwvdzsDml4dJdxKgXwgkKf0SG6romRy-U0OQI1o2FGtB-uK3c5Zh4Z52z51Wl9qvlWn2H-8ca3CF5ykl-6Fv2xsPq4n2Ifa4qDI3jsNyGDf8LF-aCJDEFzMDuuSQdd_tw2QSO7q_EbaVKfYf6nXUSg_g4ix5WaPCR3VMv4phCUlJAKnm8nfReH5rHfbtpnWY2Lgb1DL4emVUCMpshlLi4AOtg=w855-h185-no)
* Run [memtier_benchmark](https://github.com/RedisLabs/memtier_benchmark) **3x** in sequential order (**mingw->cygwin->mingw->cygwin->mingw->cygwin**). See memtier_benchmark run args below:
<table>
  <tr>
    <th>Options</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>--protocol</td>
    <td>memcache_text</td>
  </tr>
  <tr>
    <td>--run-count</td>
    <td>3</td>
  </tr>
  <tr>
    <td>--clients</td>
    <td>100</td>
  </tr>
  <tr>
    <td>--threads</td>
    <td>10</td>
  </tr>
  <tr>
    <td>--requests</td>
    <td>1000</td>
  </tr>
  <tr>
    <td>--randomize</td>
    <td></td>
  </tr>
  <tr>
    <td>--random-data</td>
    <td></td>
  </tr>
</table>

* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool once to see the CPU usage while [memcached-mingw](https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip)'s benchmark is on-going and exit the tool.
![MinGW Testing](https://lh3.googleusercontent.com/5Cd9_JEyupSxnb4IqYBaTVTE7QCxWFbr3IpMCVJ5j_VaNQyaq05vHrtM0xUS9wd59U2BhqiahRFzzvwyjw4Hjf5wY-vrC_ovbpeg57KAL4h1FsfZD8kLXka2i_a8Etf0F9YfYMRoIP0gvgKrbOCG-QPC6BH7Nbcvpn5GstsO5dfvtQ6urwHAZjRb1bAUzYN1ZPZF8ZfYgLwo6ImrG3U2sZwl_p3UUbTB3H4h25KiJiGp7d7O9czArkSuCta33BKWU7wfjcD3SnrROWgc3uPIi6gYMfkG2WQW4qFagseoUlTmJ0_O3xpcihkLeOypj2IrGP64eG9HUu3GNP3g6zAGoIFSf-PARZELf5PgyuCEo3I3lgPaUi6ipYEQw51bSU67ymj_0M1tJ8aJJ9XO4L__l0_9jOVSK23xZIQkGySNXZ7PHpjO6yJU1TQY9DeSMTGTiaPN1Z3LAjZa0PiB1dRgrIIb-AbUHn_oDMQCMaFK0HrIkfB4lXIKy-Zg0lLRU55A6qGOCXLKCbCwCcrIH5N8x5Ap3DOjZ4HzdbiPnFtWG-Yl4sKc1HvszBRpm6sRacGDfH29ZlZwaaBlECkSSK8aIxZLQX_c0kK1CBBFWmS7O1LL9fXEk8TrH5I4qEeISFLMsJmmDfVlzd4wvKLyujocEHwTUvQYtX_x9U1DCP7WMSsOqjEnBwWPf6e3f8Y=w855-h185-no)
* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool once to see the CPU usage while [memcached-cygwin](https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe)'s benchmark is on-going and exit the tool.
![Cygwin Testing](https://lh3.googleusercontent.com/eSdm87cO_6wT-5Ebt0KqCQRTOS5MHO15_hND5YmtF-GP350gtlxOLKhOc29LqtC3PgfosKAgwfswDd1nctmdWfMEMpFGwW_CyRz7SWivfI31yMCdSiHgchIGi_zCGVl_7NqvlfO6hWAcEjN4blqLMM8OplTrZvqz9EGSIczhwEM0HXedhJ4TkbzlkreWttMSRbIvKJKm0mlJCccBISZHzs3LlYdQmdYpAXWqrxNq87O2d6TpEOZL93dmXaPh8saqZqVETmgF7mD7Uazt1BxoIBD6tcuab0v_os9xLZoMxKE3m0IFLrDMnwfZdTnwe_BQ8ToGgrN76DGh9vuEsgEDySxQ81hsBtYuVrme-dJ7krwdflDAIi7SwI6GMYMyT_FVNTb5bpp9IpcnRb8DtcyPVpt8CnXGl9nRmumGb9x1hCpkiJTo88JUZ9F5u-uF8xQmLZN-vCouo3etZPXeUV4InRQsV-zaPKocg7EtFjrkQAOK6thi6CtSEXk2mo5cIIw_G3QptCA8PwuzDJvp2vuhgU4NDULBaaY_SBf8P8YmmVNVY7UMCCdZW1pw6LBezE4b6xkO5Wxv9vPy_unW7x1iovCnJXCF6-z-C5NRJhJo_3866wIcoK-LDhiston9AtosgVUI3AvSXk25mfBvkjeUvozhOIE3dRp-yseLdQ3LvuQL7DPdx43BronlCNg=w855-h186-no)
* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool to see the RAM and CPU usage of the 2 programs after benchmark is done and exit the tool.
![Test End](https://lh3.googleusercontent.com/5gatXcAVyqQMMxjazdl39Kedqh1GXCLt4q5xYHWcUHTWgymIHIVG2XFnCP6mRTTL25LXKpGRz5geJ6_j14sXuqpB3dJnbz_tJwpNQ0AXM4z4IF2lgWglFgN9MWVYnVNqtIHOGatRYH_HLAX5Nf7EVlRw1x-MraS4u_GXTMyqLDKPOGUsc6c3AmK48Z2S7DwqHLC0RfAGu-JR2KfeXjhEJZLmskgWuzrlP0ykxvAxwUajYQfkDUmkdbVWiXeV4pRoUvyo18aNha1D9Tfit7eVQNgt4jiF-S6sZGwtjSsYAL0Fw_Y0u9eYQeYnyoDjYfK7ezt0RbfxwbpkP9fi1Sz7aENQ9gSOP8IAuDOZ1QrXShY2RPIbhTpq78O1caz87fmXIQfUC0SVgH47pZx055l2wToYizAyJDUtuR6Ht-ew6_FhlTgqRzgaa5u6scwpzAhqQEBRrH3GpK0Tw6t7nzP2AwXyjVzprI0nkTJdF9NBwjWaMAep2r5sCgLf8Rj0ElwdaiwUT64OJE6PM56E55yq1q-t9R1AdRwJ4YyDz_ZRP75b0B4YAkPxvChRxco1YER_e9kRNuZ0f9-kOrx9bXPOZ5hvbqi25sNfiqmcAkYvd-najM_N3YO_anZGs1SJ6dEbHlJZVsFgVMt-l8nV4tHK5uA3KjN2X5Ln9gGiH9AGmktaEGzWETP2SG7CHNo=w855-h186-no)
### CPU usage
<table>
  <tr>
    <th></th>
    <th>No Clients</th>
    <th>Test On-going</th>
    <th>CPU Time Consumed</th>
    <th>Increase</th>
    <th>User Time</th>
    <th>System Time</th>
  </tr>
  <tr>
    <td><a href="https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe">memcached-cygwin</a></td>
    <td>&gt; 0.50%</td>
    <td>&gt; 35%</td>
    <td>19:06.671 mins</td>
    <td>73%</td>
    <td>459.06 secs</td>
    <td>687.61 secs</td>
  </tr>
  <tr>
    <td><a href="https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip">memcached-mingw</a></td>
    <td>&lt; 0.01 %</td>
    <td>&lt; 25 %</td>
    <td>11:04.328 mins</td>
    <td></td>
    <td>107.76 secs</td>
    <td>556.67 secs</td>
  </tr>
</table>

### Speed/Throughput/Latency (Average)
<table>
  <tr>
    <th></th>
    <th>Sets Ops/sec</th>
    <th>Increase</th>
    <th>Gets Ops/sec</th>
    <th>Increase</th>
    <th>Sets Latency</th>
    <th>Increase</th>
    <th>Gets Latency</th>
    <th>Increase</th>
  </tr>
  <tr>
    <td><a href="https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe">memcached-cygwin</a></td>
    <td>1296.85</td>
    <td>7.66%</td>
    <td>12954.27</td>
    <td>7.65%</td>
    <td>82.29</td>
    <td>18.53%</td>
    <td>77.91</td>
    <td>12.56%</td>
  </tr>
  <tr>
    <td><a href="https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip">memcached-mingw</a></td>
    <td>1408.26</td>
    <td></td>
    <td>14067.15</td>
    <td></td>
    <td>69.42</td>
    <td></td>
    <td>69.22</td>
    <td></td>
  </tr>
</table>

### RAM footprint
<table>
  <tr>
    <th></th>
    <th>Private Bytes Before Test</th>
    <th>Private Bytes After Test</th>
    <th>Threads Before Test</th>
    <th>Threads After Test</th>
  </tr>
  <tr>
    <td><a href="https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe">memcached-cygwin</a></td>
    <td>8.32MB</td>
    <td>81.43MB</td>
    <td>18</td>
    <td>20</td>
  </tr>
  <tr>
    <td><a href="https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip">memcached-mingw</a></td>
    <td>2.67MB</td>
    <td>73.59MB</td>
    <td>10 (Same upstream)</td>
    <td>10</td>
  </tr>
</table>

### Disk footprint
<table>
  <tr>
    <th></th>
    <th>Total Size</th>
    <th>Remarks</th>
  </tr>
  <tr>
    <td><a href="https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe">memcached-cygwin</a></td>
    <td>7.09MB</td>
    <td>memcached-tls.exe + DLLs</td>
  </tr>
  <tr>
    <td><a href="https://bintray.com/jefty/generic/download_file?file_path=memcached-1.6.3-win64-mingw.zip">memcached-mingw</a></td>
    <td>1.97MB</td>
    <td>memcached.exe only</td>
  </tr>
</table>

Details with logs: https://drive.google.com/file/d/1mCoJM60G-l-UZA_mkMKtDSSQ0cIwrGRK/view?usp=sharing