**NOTE**: We are running [a public TUF-secured PyPI mirror](http://mirror1.poly.edu) with our [automation for creating, updating and destroying a TUF-secured PyPI mirror](https://github.com/dachshund/pypi.updateframework.com). If the demonstration does not work as expected, please wait until the mirror updates itself and try again later. Also, the PyPI mirror is not being kept continuously up-to-date (it is a static snapshot of PyPI on September 10 2013), but [this will change soon](https://github.com/theupdateframework/pypi.updateframework.com/issues/9). Thanks for your patience!

## Set up virtualenv

On GNU/Linux or Apple OS X:
```bash
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pipovertuf
$ source pipovertuf/bin/activate
```

On Microsoft Windows:
```bat
:: Download virtualenv-1.10.1.tar.gz from https://pypi.python.org/pypi/virtualenv
:: Extract virtualenv-1.10.1.tar.gz with http://www.haskell.org/haskellwiki/How_to_unpack_a_tar_file_in_windows
> python virtualenv-1.10.1\virtualenv.py --no-site-packages pipovertuf
> pipovertuf\Scripts\activate
:: On PowerShell, you should read: http://www.virtualenv.org/en/latest/#activate-script
:: On any shell, you should read: http://www.virtualenv.org/en/latest/#windows-notes
```

## Install TUF and pip+TUF

On GNU/Linux, Apple OS X or Microsoft Windows:
```bash
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/develop.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/tuf-master.zip
```

(Note that here we replace the virtualenv copy of pip with our modified version of pip.)

### Build TUF

On GNU/Linux:
```bash
# This is for PyCrypto, which is now a dependency of TUF for portable cryptography.
$ sudo apt-get install libgmp-dev python-dev
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/develop.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/tuf-master.zip
```

## Test the TUF-enabled pip client

```bash
$ pip install Django
[2013-09-11 14:36:08,490 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking Django
[2013-09-11 14:36:08,493 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-11 14:36:08,494 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/Django/
[2013-09-11 14:36:08,496 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-09-11 14:36:08,503 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1356) < required_length (2048)
[2013-09-11 14:36:08,504 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1356 bytes, but expected 2048 bytes. There is a difference of 692 bytes!
[2013-09-11 14:36:08,510 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/release.txt.gz
[2013-09-11 14:36:08,519 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: c117a65bd52b6e05235ca50738d465b95868635b5aa0b4520e8b4cd2314c52cd
[2013-09-11 14:36:08,579 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/targets.txt
[2013-09-11 14:36:08,581 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 7794388bcdf7da7154a11cb0121f59b76a19ca33cb5d552a34460cdf4e380482
[2013-09-11 14:36:08,587 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed.txt.gz
[2013-09-11 14:36:08,591 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: db4338e8ae7f72d4d14f336ec08f103b4b442f2834cc6266c9347f71f081049f
[2013-09-11 14:36:08,803 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/bb0.txt
[2013-09-11 14:36:08,807 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 30fd99f71f57a80aa0a13e06e787612ea76075af7768371f6cff68f85f55d87f
[2013-09-11 14:36:08,837 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/targets/simple/Django/index.html
[2013-09-11 14:36:08,870 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 5f3e004863d73c7375c7b8600dd705ca995b01bfc0c73668d3044bf56f005add
[2013-09-11 14:36:08,912 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-11 14:36:08,912 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.5.2.tar.gz
[2013-09-11 14:36:08,912 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-09-11 14:36:08,914 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1356) < required_length (2048)
[2013-09-11 14:36:08,915 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1356 bytes, but expected 2048 bytes. There is a difference of 692 bytes!
[2013-09-11 14:36:09,070 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/53c.txt
[2013-09-11 14:36:09,073 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: e9982eff321ed9494a38a96b831009f317941239189ebe78d335ad4e81bee2da
[2013-09-11 14:36:09,100 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://mirror1.poly.edu/targets/packages/source/D/Django/Django-1.5.2.tar.gz
[2013-09-11 14:36:09,412 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 9a4b19adaaa096843425d426ffbeb928e85d861ff9c106527cb747dc67b434da
  Downloading Django-1.5.2.tar.gz (unknown size): 8.0MB downloaded
  Running setup.py egg_info for package Django
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
Installing collected packages: Django
  Running setup.py install for Django
    changing mode of build/scripts-2.7/django-admin.py from 644 to 755
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
    changing mode of /tmp/pipovertuf/bin/django-admin.py to 755
Successfully installed Django
Cleaning up...
[2013-09-11 14:36:13,988 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

TUF logging (which silently writes to a file by default) has been copied to the console so that you may see that TUF is actively working to protect your use of pip.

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