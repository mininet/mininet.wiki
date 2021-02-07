### Mininet 2.3.0 beta

Welcome to [Mininet 2.3.0 beta](/mininet/mininet/releases).

Please read these Release Notes carefully, and enjoy using Mininet!

* [Python 3 Support](#python-3-support)
* [Security Warnings and Advisories](#security-warnings-and-advisories)
* [Errata](#errata)
* [Acknowledgments](#acknowledgments)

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

      echo py sys.version_info | sudo mn -v output

  or

      sudo mn
      ...
      mininet> py sys.version_info
  
### Other Features and Changes

* Mininet continuous integration (CI) testing has switched from Travis to Github Actions. Thanks to Travis.org for years of helpful CI support for Mininet and other open source projects.

* Mininet CI testing currently tests Mininet 2.3.0 on Ubuntu 20.04, 18.04, 16.04 for 64-bit/amd64 and 16.04 for 32-bit/i386.

* Premade Mininet VMs are currently being built on an experimental basis using Github Actions at https://github.com/mininet/vm-build/actions .

* Many scripts in the Mininet source tree now start with `#!/usr/bin/env python` to facilitate use with `virtualenv`. See below for important security information.

### Security Warnings and Advisories

Scripts included in Mininet 2.3.0 (such as `mn` and `examples/*` now use `#!/usr/bin/env python` to facilitate direct use with `virtualenv`. This seems like the right thing to do to make it easier to use Mininet with
`virtualenv` (and potentially Python IDEs that use `virtualenv`.)

However, it is worth noting that this could open up a security hole or reliability issue if you end up executing an unexpected Python interpreter in your path.

When `mn` is installed (for example using `install.sh -n` or `PYTHON=python sudo make install` this `#!` line will be changed to refer to the interpreter used for the installation.

Note that Mininet in general runs as `root` (at least until we change it to use more granular capabilities) so for safety we recommend running it in a virtual (or other) machine that you don't mind destroying accidentally. If you run it in your main OS, you should be careful to avoid running unexpected or undesired code with `root` privileges. Note that VM execution isn't 100% secure; virtual drivers often contain bugs that can enable VM escape or privilege escalation.

Official Mininet 2.3.0 VMs do not include SSH keys; instead they are regenerated in `/etc/rc.local`. We do not recommend creating, duplicating or distributing Mininet (or other) VM images with identical SSH keys (as some people have done for courses, tutorials, etc.) since using identical, publicly visible SSH keys compromises SSH privacy and also allows the VM image to be impersonated or MITMed.

### Errata

**`TCLink` seems to be applying delay on both sides of a link**, resulting in double the specified delay. This probably warrants further investigation. See issue [#1029](/mininet/mininet/issues/1029). If you are using `TCLink`, be sure to verify that the RTT is what you expect. This behavior may change in a future release.

`rc-local.service` is not running correctly in Ubuntu 18.04 Mininet 2.3.0b2 VMs such as
`mininet-2.3.0b2-210131-ubuntu-18.04.5-server-amd64.ovf`. This causes `sshd` to fail because
its keys are generated. To fix this and generate new keys, run

    sudo dpkg-reconfigure openssh-server

This is fixed in `master` and should be reflected in the next set of 2.3.0 VM images.

To generate the API documentation, we are still using the older `doxypy` and installing it using `pip`. We may switch from `doxypy` to `doxypypy` in the future, but `python3-doxypypy` see=ms to be broken in Ubuntu 20.04. Hopefully this will be fixed in the future and we may be able to switch to `doxypypy`.

### Acknowledgments

Thanks to all of the Mininet users and contributors!