## Built-in Tests

* memcached's **testapp** and the Perl-based test harness are also ported to easily verify that the port is working as expected.
* __*make test*__ will execute __*testapp.exe*__, __*sizes.exe*__, and the Perl-based test harness (same as upstream). **NOTE**: Perl's behavior in Windows is significantly different on *nix (e.g. won't automatically terminate) maybe because of fork. Just execute the Perl-based test harness on *nix environment and **export WINE_TEST=1** before the test.

## External Tests
* [mc-crusher](https://github.com/memcached/mc-crusher)
* [libMemcached](https://libmemcached.org/libMemcached.html)'s **memcslap**.
