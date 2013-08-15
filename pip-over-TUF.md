**NOTE**: We are running [a public TUF-secured PyPI mirror](http://mirror1.poly.edu) with our [automation for creating, updating and destroying a TUF-secured PyPI mirror](https://github.com/dachshund/pypi.updateframework.com). If the demonstration does not work as expected, please wait until the mirror updates itself and try again later. Also, the PyPI mirror is not being kept continuously up-to-date (it is a static snapshot of PyPI on August 14 2013), but [this will change soon](https://github.com/theupdateframework/pypi.updateframework.com/issues/9). Thanks for your patience!

## Set up virtualenv

```bash
$ cd /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pipovertuf
$ source pipovertuf/bin/activate
```

## Install TUF and pip+TUF

```bash
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/path_hash_prefix.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/tuf-master.zip
```

(Note that here we replace the virtualenv copy of pip with our modified version of pip.)

## Test the TUF-enabled pip client

```bash
$ pip install Django
[2013-08-14 18:18:35,760 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-08-14 18:18:35,760 UTC] [tuf.interposition] [WARNING][warn:44@utility.py] Skipping HEAD request to https://pypi.python.org/simple/Django/ because it is not a GET request.
Downloading/unpacking Django
[2013-08-14 18:18:35,799 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-14 18:18:35,799 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/Django/
[2013-08-14 18:18:35,803 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-14 18:18:35,820 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/release.txt.gz
[2013-08-14 18:18:35,828 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 127bf82c5d0b873ebb6706ab77aee73ff5c88a1213de32543c79157c34239744
[2013-08-14 18:18:35,900 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets.txt
[2013-08-14 18:18:35,903 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 6b918f504e4c6ac8e5e61ee6527e74946bf5d9103cdd23c97d4e48ceb513da50
[2013-08-14 18:18:35,910 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed.txt.gz
[2013-08-14 18:18:35,914 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: d21db0e6972ac5aacfbe02eae0064b873d56c225ed820351a2939063cd06b3a1
[2013-08-14 18:18:36,163 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/bb0.txt
[2013-08-14 18:18:36,171 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 7cdc2cdf82ae14e847524b69a3a23962d6f1850af2c1fa44024c8551b662522f
[2013-08-14 18:18:36,217 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/simple/Django/index.html
[2013-08-14 18:18:36,221 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 5da65da0240e0e428bd24c7ecf46125b024c2b71202197577a0c179bd957169a
[2013-08-14 18:18:36,261 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-14 18:18:36,262 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.5.1.tar.gz
[2013-08-14 18:18:36,262 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-14 18:18:36,434 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/8cc.txt
[2013-08-14 18:18:36,441 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 7504146d826c711f30e7df0e3fe0af61e45059897221106e44113cfbf18c6e75
[2013-08-14 18:18:36,481 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/packages/source/D/Django/Django-1.5.1.tar.gz
[2013-08-14 18:18:37,208 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 885fadcbb8963c0ccda5d9d2cca792970b0289b4e662406b2de2b736ff46123d
  Downloading Django-1.5.1.tar.gz (unknown size): 8.0MB downloaded
  Running setup.py egg_info for package Django
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
Installing collected packages: Django
  Running setup.py install for Django
    changing mode of build/scripts-2.7/django-admin.py from 664 to 775
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
    changing mode of /tmp/test/bin/django-admin.py to 775
Successfully installed Django
Cleaning up...
[2013-08-14 18:18:42,894 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

TUF logging (which silently writes to a file by default) has been explicitly directed to the console so that you may see that TUF is actively working to protect your use of pip.

## Stress testing pip without and with TUF

[A simple Bash script to find out whether pip with TUF fails where pip without TUF does not.](https://gist.github.com/dachshund/6216561)

### How efficient is it?

Presently, downloading any package for the very first time will incur an overhead of about 111KB.
This is computed as: 1.3KB (timestamp.txt) + 48.5KB bytes (release.txt.gz) + 3.5KB bytes (targets.txt) + 16KB bytes (targets/unclaimed.txt.gz) + 41.7KB (targets/unclaimed/BIN.txt) = 111KB.

Assuming no changes to target delegations, downloading any package from a new release will incur a smaller overhead of about 91KB.   Computed as: 1.3KB (timestamp.txt) + 48.5KB bytes (release.txt.gz) + 41.7KB (targets/unclaimed/BIN.txt) = 91.5KB.

Assuming no changes to target delegations, downloading any package from an old release will incur a smaller overhead of about 43KB with 1.3KB (timestamp.txt) + 41.7KB (targets/unclaimed/BIN.txt) = 43KB. If the bin has already been downloaded, then the overhead will only be about 1.3KB (timestamp.txt).

The total amount of TUF metadata is 45MB (0.08%) for 54GB of PyPI data, and as you see from the calculations above, we only ever download a fraction of the TUF metadata to download any PyPI package.

### How stable is it?

In a stress test of 1,972 (5.87%) randomly chosen packages from a total of 33,623 packages, we found that pip with TUF failed to install only 20 (1.01%) of those packages. We know the reasons for the failures which are documented in the next section. If you see a failure that is not explained by these known issues, please [report it on our bug tracker](https://github.com/theupdateframework/pip/issues).

Your stress tests results may vary because every test randomly shuffles the order of packages. Furthermore, we have not yet publicly shared our temporary workaround for [an issue which affects the stress test results](https://github.com/theupdateframework/pip/issues/3).

### How does it work?

We refer to you our [design document on securing PyPI and pip with TUF](https://docs.google.com/document/d/1sHMhgrGXNCvBZdmjVJzuoN5uMaUAUDWBmn3jo7vxjjw/edit?usp=sharing) for more details.

## Known issues

* TUF does yet not work out-of-the-box on [Microsoft Windows](https://github.com/theupdateframework/tuf/issues/35) and [Apple OS X](https://github.com/theupdateframework/tuf/issues/68).
* The TUF-secured PyPI mirror needs to [keep reasonably up-to-date with the official PyPI index](https://github.com/theupdateframework/pypi.updateframework.com/issues/9).
* pip with TUF does not yet have the luxury of [being corrected about misspelled PyPI packages](https://github.com/theupdateframework/pip/issues/3).
* [pip with TUF](https://github.com/theupdateframework/pip/issues/1) does not yet communicate via SSL to the [TUF-secured PyPI mirror](https://github.com/theupdateframework/pypi.updateframework.com/issues/8).
* pip with TUF should [correctly handle package names with Unicode characters](https://github.com/theupdateframework/pip/issues/4).
* The TUF-secured PyPI mirror should [require the proper number of keys for every role](https://github.com/theupdateframework/pypi.updateframework.com/issues/2).
* The TUF-secured PyPI mirror should [require the proper metadata expiry time for every role](https://github.com/theupdateframework/pypi.updateframework.com/issues/10).
* [Some PyPI requests are not subject to interposition](https://github.com/theupdateframework/pip/issues/2).