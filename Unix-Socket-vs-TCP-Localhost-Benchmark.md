### Unix Socket vs TCP Localhost Benchmark

Using same test as [Why native?](https://github.com/jefyt/memcached-windows/wiki/Why-native%3F) wiki, below is the result of comparing unix socket and TCP localhost performance:

![Unix Socket vs TCP Localhost](https://jef.yt/memcached/files/unix-socket_vs_localhost2.png)

**NOTE**: This is not Ubuntu vs Windows comparison but Unix Socket vs TCP Localhost. Ubuntu is running on Windows' VirtualBox so it's expected slower. Purpose is to measure the relative advantage of unix socket over TCP localhost on each OS environment.

