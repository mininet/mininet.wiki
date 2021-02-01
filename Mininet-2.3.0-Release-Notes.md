*2.3.0 beta*

### Python 3 Support

Mininet 2.3.0 brings **Python 3** support to Mininet!

  Python 2 is still supported by Mininet 2.3.0, but it may become harder to use over time because of official deprecation by the CPython project as well as eroding support from Linux distributions such as Ubuntu. Nonetheless it should be possible to install both Python 2 and Python 3 versions of Mininet in Ubuntu 20.04 LTS, and the Mininet 2.3.0 VMs include both Python 2 and Python 3. In the future we may wish to explore running under `pypy` for Python 2 as it may be better supported.

  To install a Python 2 `mn` command:

      PYTHON=python2 mininet/util/install.sh -n

  To install Python 3 `mn`:

      PYTHON=python3 mininet/util/install.sh -n

  Note that `-n` just installs `mn` and the base Mininet dependencies. Typically for a minimal usable Mininet
  you might want `-nfv` for Mininet, the (OpenFlow 1.0) user switch and controller, and Open vSwitch.

  To run `mn` using Python 3 explicitly:

      sudo python3 `which mn`

  To run `mn` using Python 2 explicitly:

      sudo python2 `which mn`

  To find out which version of Python `mn` is using by default:

      printf "px from sys import version_info;print(version_info)" | sudo mn -v output
  
### Other Features and Changes

* Mininet continuous integration (CI) testing has switched from Travis to Github Actions. Thanks to Travis.org for years of helpful CI support for Mininet and other open source projects.

* Mininet CI testing currently tests Mininet 2.3.0 on Ubuntu 20.04, 18.04, 16.04 for 64-bit/amd64 and 16.04 for 32-bit/i386.

* Mininet VMs are currently being built on an experimental basis using Github Actions at https://github.com/mininet/vm-build/actions .

### Errata

Currently `rc-local.service` is not running correctly in Ubuntu 18.04 Mininet VMs such as
`mininet-2.3.0b2-210131-ubuntu-18.04.5-server-amd64.ovf`. This causes `sshd` to fail because
its keys are generated. To fix this and generate new keys, run

    sudo dpkg-reconfigure openssh-server


### Acknowledgments

Thanks to all of the Mininet users and contributors!