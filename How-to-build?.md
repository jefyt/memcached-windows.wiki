## Build Dependencies

* [libevent](https://libevent.org/) (Same as upstream. Statically linked.)
* [OpenSSL](https://www.openssl.org/) (Default. Statically linked.)
* [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) (Optional. Statically linking Google's [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) generates smaller (**~34%**) executable.)

## Pre-built Binaries

<table>
  <tr>
    <th>OSS</th>
    <th>Link</th>
  </tr>
  <tr>
    <td>libevent</td>
    <td><a href='https://bintray.com/jefty/generic/libevent-windows/_latestVersion'><img src='https://api.bintray.com/packages/jefty/generic/libevent-windows/images/download.svg'></a></td>
  </tr>
  <tr>
    <td>OpenSSL</td>
    <td><a href='https://bintray.com/vszakats/generic/openssl/_latestVersion'><img src='https://api.bintray.com/packages/vszakats/generic/openssl/images/download.svg'></a></td>
  </tr>
  <tr>
    <td>BoringSSL</td>
    <td><a href='https://bintray.com/jefty/generic/boringssl-windows/_latestVersion'><img src='https://api.bintray.com/packages/jefty/generic/boringssl-windows/images/download.svg'></a></td>
  </tr>
</table>

## Building on Windows Host (IDE-based, recommended for easier debugging)

* Download and install [Mingw-w64](http://mingw-w64.org/) compiler (see https://sourceforge.net/projects/mingw-w64/files/)
* Download **config.h** from https://bintray.com/jefty/generic/memcached-windows/_latestVersion (e.g. 	
*memcached-x.x.x-win64-mingw.zip/include/config.h*) and save in memcached root directory.
* Build [libevent](https://libevent.org/)'s static library or download pre-built
* Build [OpenSSL](https://www.openssl.org/)'s static library or download pre-built
* Download, install, and run [Code::Blocks IDE](http://www.codeblocks.org/downloads)
* Set the installed MinGW as the default compiler of Code::Blocks IDE
* Set the default compiler's **LIBEVENTDIR** custom variables to the location of libevent (dir with include and lib subdirs).
* Set the default compiler's **SSLDIR** custom variables to the location of libevent (dir with include and lib subdirs).
* Open **mingw/memcached.workspace** workspace from **Code::Blocks IDE**
* Build and/or debug using the IDE
* Artifacts: **mingw/bin/Debug**, **mingw/bin/Release**

## Building on Linux Host (configure)

* Install **gcc-mingw-w64 autoconf automake libtool**. **NOTE**: [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) requires **nasm golang** packages.
* Cross-build [libevent](https://libevent.org/)'s static library or download pre-built
* Cross-build [OpenSSL](https://www.openssl.org/)'s static library or download pre-built
* *./autogen.sh*
* *ac_cv_c_alignment=none* *ac_cv_libevent_dir=/path/to/libevent ac_cv_libssl_dir=/path/to/boringssl ./configure --host=(x86_64/i686)-w64-mingw32 --enable-tls --enable-extstore --disable-seccomp --disable-sasl  --disable-sasl-pwdb --disable-coverage --disable-docs*
* *make*
* *make test*

## Building on Linux Host (Reproducible binaries with autotest using Wine)

**NOTE:** This takes time since [libevent](https://libevent.org/) will be downloaded and built from source. **memcached**'s __*make test*__ and __*make test_tls*__ will also be executed automatically.
* Install **gcc-mingw-w64 autoconf automake cmake libtool curl git gpg python3-pip make libssl-dev zip zstd time jq dos2unix wine64 wine32 perl**. **NOTE**: [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) requires **nasm golang** packages.
* cd **mingw/build/**
* *./_build.sh*

Environment variables to customize *./_build.sh*
* Set **TLS_BORINGSSL=1** env to use [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) instead of [OpenSSL](https://www.openssl.org/).
* Set **FULL_SSL_TEST=1** env to automatically execute __*make test_tls*__. Only __*make test_basic_tls*__ is executed by default.
* Set **CRUSHER_TEST=1** env to automatically execute [mc-crusher](https://github.com/memcached/mc-crusher) test. By default this is limited only to **30 seconds per [mc-crusher](https://github.com/memcached/mc-crusher)/conf/*** with a total duration of around **10 minutes** per build. Set **CRUSHER_DURATION** env to customize.

**Artifacts**:
<table>
    <tr>
        <th>File</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>memcached-VERSION-win32-mingw.tar.xz</td>
        <td>Win32 tar.xz format</td>
    </tr>
    <tr>
        <td>memcached-VERSION-win32-mingw.zip</td>
        <td>Win32 zip format</td>
    </tr>
    <tr>
        <td>memcached-VERSION-win64-mingw.tar.xz</td>
        <td>Win64 tar.xz format</td>
    </tr>
    <tr>
        <td>memcached-VERSION-win64-mingw.zip</td>
        <td>Win64 zip format</td>
    </tr>
    <tr>
        <td>hashes.txt</td>
        <td>SHA256 and SHA512 of the above files</td>
    </tr>
    <tr>
        <td>all-mingw-VERSION.zip</td>
        <td>All of the above files</td>
    </tr>
</table>
