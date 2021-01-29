*work in progress - 2.3.0 beta coming soon!*

### Features and Changes

* Mininet 2.3.0 brings **Python 3** support to Mininet!

  Python 2 is still supported by Mininet, but it may become harder to use because of official deprecation by the CPython project as well as eroding support from Linux distributions such as Ubuntu. Nonetheless it should be possible to install both Python 2 and Python 3 versions of Mininet in Ubuntu 20.04 LTS, and the Mininet 2.3.0 VMs include both Python 2 and Python 3. In the future we may wish to explore running under `pypy` for Python 2 as it may be better supported.

* Mininet continuous integration (CI) testing has switched from Travis to Github Actions. Thanks to Travis.org for years of helpful CI support for Mininet and other open source projects.

* Mininet CI testing currently tests Mininet 2.3.0 on Ubuntu 20.04, 18.04, 16.04 for 64-bit/amd64 and 16.04 for 32-bit/i386.

* Mininet VMs are currently being built on an experimental basis using Github Actions at https://github.com/mininet/vm-build/actions .

### Errata

(TBD)

### Acknowledgments

Thanks to all of the Mininet users and contributors!