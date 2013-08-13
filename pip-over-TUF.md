**NOTE**: We are running [a public TUF-secured PyPI mirror](http://mirror1.poly.edu) with our [automation for creating, updating and destroying a TUF-secured PyPI mirror](https://github.com/dachshund/pypi.updateframework.com). If the demonstration does not work as expected, please wait until the mirror updates itself and try again later. Thanks for your patience!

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

## Check out the TUF-enabled pip client

```bash
$ pip install Django
[2013-08-13 18:10:27,720 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking Django
[2013-08-13 18:10:27,722 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-08-13 18:10:27,722 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/Django/
[2013-08-13 18:10:27,725 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-13 18:10:27,766 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/release.txt.gz
[2013-08-13 18:10:27,866 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 3286e793754d31592785f94ad9456a25528ace3745d3e02ee765f960ad58dd29
[2013-08-13 18:10:27,932 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets.txt
[2013-08-13 18:10:27,949 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 6b918f504e4c6ac8e5e61ee6527e74946bf5d9103cdd23c97d4e48ceb513da50
[2013-08-13 18:10:27,963 UTC] [tuf] [INFO][_visit_child_role:1839@updater.py] Child role u'targets/unclaimed' has target u'simple/Django/index.html'
[2013-08-13 18:10:27,964 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed.txt.gz
[2013-08-13 18:10:28,016 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: d21db0e6972ac5aacfbe02eae0064b873d56c225ed820351a2939063cd06b3a1
[2013-08-13 18:10:28,140 UTC] [tuf] [INFO][_visit_child_role:1839@updater.py] Child role u'targets/unclaimed/bb0' has target u'simple/Django/index.html'
[2013-08-13 18:10:28,147 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/bb0.txt
[2013-08-13 18:10:28,252 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 7cdc2cdf82ae14e847524b69a3a23962d6f1850af2c1fa44024c8551b662522f
[2013-08-13 18:10:28,286 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/simple/Django/index.html
[2013-08-13 18:10:28,302 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 5da65da0240e0e428bd24c7ecf46125b024c2b71202197577a0c179bd957169a
[2013-08-13 18:10:28,349 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-08-13 18:10:28,349 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.5.1.tar.gz
[2013-08-13 18:10:28,349 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/timestamp.txt
[2013-08-13 18:10:28,368 UTC] [tuf] [INFO][_visit_child_role:1839@updater.py] Child role u'targets/unclaimed' has target u'packages/source/D/Django/Django-1.5.1.tar.gz'
[2013-08-13 18:10:28,417 UTC] [tuf] [INFO][_visit_child_role:1839@updater.py] Child role u'targets/unclaimed/8cc' has target u'packages/source/D/Django/Django-1.5.1.tar.gz'
[2013-08-13 18:10:28,423 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/metadata/targets/unclaimed/8cc.txt
[2013-08-13 18:10:28,459 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 7504146d826c711f30e7df0e3fe0af61e45059897221106e44113cfbf18c6e75
[2013-08-13 18:10:28,489 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://mirror1.poly.edu/targets/packages/source/D/Django/Django-1.5.1.tar.gz
[2013-08-13 18:10:31,002 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 885fadcbb8963c0ccda5d9d2cca792970b0289b4e662406b2de2b736ff46123d
  Downloading Django-1.5.1.tar.gz (unknown size): 8.0MB downloaded
  Running setup.py egg_info for package Django
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
Installing collected packages: Django
  Running setup.py install for Django
    changing mode of build/scripts-2.7/django-admin.py from 664 to 775
    
    warning: no previously-included files matching '__pycache__' found under directory '*'
    warning: no previously-included files matching '*.py[co]' found under directory '*'
    changing mode of /tmp/pipovertuf/bin/django-admin.py to 775
Successfully installed Django
Cleaning up...
[2013-08-13 18:10:35,160 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

## Stress testing pip without and with TUF

[A simple Bash script to find out whether pip with TUF fails where pip without TUF does not.](https://gist.github.com/dachshund/6216561)