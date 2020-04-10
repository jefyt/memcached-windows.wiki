## Build Dependencies

* [libevent](https://libevent.org/) (Same as upstream. Statically linked.)
* [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) (Upstream is [OpenSSL](https://www.openssl.org/). Statically linking Google's [BoringSSL](https://boringssl.googlesource.com/boringssl/+/refs/heads/chromium-stable) generates smaller (**~34%**) executable.)