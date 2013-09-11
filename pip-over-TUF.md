**UPDATE**: As of September 10 2013, we are working on releasing a better version of TUF which will break these instructions. Stay tuned for more news soon.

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
[2013-08-15 17:20:49,638 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking Django
[2013-08-15 17:20:49,640 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-15 17:20:49,640 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/Django/
[2013-08-15 17:20:49,642 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-15 17:20:49,658 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/release.txt.gz
[2013-08-15 17:20:49,666 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 1a8adbf2cdbe7407d929c21df3bcb1f9e17ac29b6eac829bc23dbb27e195529a
[2013-08-15 17:20:49,739 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets.txt
[2013-08-15 17:20:49,742 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 6b918f504e4c6ac8e5e61ee6527e74946bf5d9103cdd23c97d4e48ceb513da50
[2013-08-15 17:20:49,750 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed.txt.gz
[2013-08-15 17:20:49,755 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: cc47b5e912cef5fcb466fa2c613c2a9cdd0f2248a6bb6373e3bd40c9831ad5e4
[2013-08-15 17:20:50,002 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/bb0.txt
[2013-08-15 17:20:50,010 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: d007cee3c4a61df37f1449c715aa6505116680a6206476048d55e4c84c7218dd
[2013-08-15 17:20:50,053 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/simple/Django/index.html
[2013-08-15 17:20:50,056 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 5f3e004863d73c7375c7b8600dd705ca995b01bfc0c73668d3044bf56f005add
[2013-08-15 17:20:50,101 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-15 17:20:50,101 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.5.2.tar.gz
[2013-08-15 17:20:50,101 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-15 17:20:50,275 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/53c.txt
[2013-08-15 17:20:50,282 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: d78108fa6fc172a08eb588be73285a081c192eb42bc8e54b36c66aa2ddb4e65c
[2013-08-15 17:20:50,322 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/packages/source/D/Django/Django-1.5.2.tar.gz
[2013-08-15 17:20:51,052 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 9a4b19adaaa096843425d426ffbeb928e85d861ff9c106527cb747dc67b434da
  Downloading Django-1.5.2.tar.gz (unknown size): 8.0MB downloaded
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
[2013-08-15 17:20:56,439 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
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