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
![Before Test](https://jef.yt/memcached/files/process_info_test_start.png)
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
![MinGW Testing](https://jef.yt/memcached/files/process_info_test_ongoing_mingw.png)
* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool once to see the CPU usage while [memcached-cygwin](https://github.com/nono303/memcached/blob/master/cygwin/x64/memcached-tls.exe)'s benchmark is on-going and exit the tool.
![Cygwin Testing](https://jef.yt/memcached/files/process_info_test_ongoing_cygwin.png)
* Run [Sysinternals Process Explorer](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) tool to see the RAM and CPU usage of the 2 programs after benchmark is done and exit the tool.
![Test End](https://jef.yt/memcached/files/process_info_test_end.png)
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