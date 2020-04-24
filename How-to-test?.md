## Built-in Tests

* memcached's **testapp** and the Perl-based test harness are also ported to easily verify that the port is working as expected.
* __*make test*__ will execute __*testapp.exe*__, __*sizes.exe*__, and the Perl-based test harness (same as upstream). 

### NOTEs

* Perl's behavior in Windows is significantly different on *nix. _**prove**_ won't automatically terminate once a single test case is finished. **Ctrl+C** must be pressed to terminate a test case. It is maybe a limitation of Perl's _**fork**_ and _**signal**_ implementation in Windows which are unspported/limited. As a workaround, just execute the Perl-based test harness on *nix environment and **export WINE_TEST=1** before the test. wine will execute the exe. This is CI build.
* Another workaround is to individually execute the test cases and just manually press **Ctrl+C**.
* Executing _**perl**_ instead of _**prove**_ can automatically terminate a test case but still not all test cases.

## External Tests
* [mc-crusher](https://github.com/memcached/mc-crusher)
* [libMemcached](https://libmemcached.org/libMemcached.html)'s **memcslap**.
* [memtier_benchmark-windows](https://github.com/jefyt/memtier_benchmark-windows)