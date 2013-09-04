Set up the virtual environment:

```bash
$ cd  /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-with-tuf
$ source pip-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/path_hash_prefix.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, suppose that we introduce the FooBar package on PyPI-with-TUF by having the "unclaimed" targets sign for it. This means that the developers of FooBar have not yet "claimed" ownership (and thus responsibility) for the package, so PyPI will use an online key to sign for all "unclaimed" targets. (This key is online to allow for continuous release of "unclaimed" PyPI targets.) This is the lowest level of security for a package on PyPI-with-TUF: we will protect the package from being tampered by a mirror or a CDN, but we cannot protect it from being tampered by an attacker who has compromised PyPI.

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.unclaimed.good/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-09-03 19:29:54,417 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-09-03 19:29:54,426 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-03 19:29:54,428 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-03 19:29:54,434 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/metadata/timestamp.txt
[2013-09-03 19:29:54,496 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/metadata/release.txt
[2013-09-03 19:29:54,504 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: a666d7dfb7ae75c0245d90e0964203bec2d0468d9b2c61c5a5d38393de8e07a3
[2013-09-03 19:29:54,507 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/metadata/targets.txt
[2013-09-03 19:29:54,516 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: b2e22f6e0d753a5401fb9d4b6f37d5a47b0e08c7fd2684fefd68a9911cd66dad
[2013-09-03 19:29:54,532 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/metadata/targets/unclaimed.txt
[2013-09-03 19:29:54,541 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 5394ccd42d619f6834891e157b2a1c7dae8c3dc138b18176b5b7e252eafab123
[2013-09-03 19:29:54,547 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/targets/simple/FooBar/index.html
[2013-09-03 19:29:54,555 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c
[2013-09-03 19:29:54,621 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-03 19:29:54,621 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-09-03 19:29:54,622 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/metadata/timestamp.txt
[2013-09-03 19:29:54,645 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.good/targets/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-09-03 19:29:54,653 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 61625f9ddd7a4435dfcb9d66b7e96416f86acf3c450967f69415de0de6848063
  Downloading FooBar-0.1.tar.gz (unknown size): 539bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.1
    
Successfully installed FooBar
Cleaning up...
[2013-09-03 19:29:55,132 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

Let us see what happens when an attacker compromises PyPI and tampers with the FooBar package targets and signs for them with the online "unclaimed" targets role key:

```bash
# POINT TO REPOSITORY WITH TAMPERED TARGETS AND TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.unclaimed.bad/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-04 15:34:29,220 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-04 15:34:29,221 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-04 15:34:29,222 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-04 15:34:29,227 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/metadata/timestamp.txt
[2013-09-04 15:34:29,256 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/metadata/release.txt
[2013-09-04 15:34:29,264 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: d6df5f260954aa9eb3c458e090b743db5e52812ff6f9dcd1cc473d741c434d0a
[2013-09-04 15:34:29,278 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/metadata/targets/unclaimed.txt
[2013-09-04 15:34:29,287 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: da703059d589fc094b71a87ee80f6da676b121a5f388cb9aa548d3d0ee48f143
[2013-09-04 15:34:29,294 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/targets/simple/FooBar/index.html
[2013-09-04 15:34:29,301 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 9da8ce87fbaa64613117c461c92fdb37e655d1dae7d0336040beeee07d8a84bf
Downloading/unpacking FooBar from https://pypi.python.org/packages/source/F/FooBar/FooBar-0.2.tar.gz#md5=10831baad99c6acbcd59103b1099d13c
[2013-09-04 15:34:29,349 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-04 15:34:29,351 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-09-04 15:34:29,352 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/metadata/timestamp.txt
[2013-09-04 15:34:29,372 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.unclaimed.bad/targets/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-09-04 15:34:29,379 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 581e922e2a06e10665e1a53226163df8975d00539ca6d5c7c7d4e6bf5fd5c994
  Downloading FooBar-0.2.tar.gz (unknown size): 552bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Found existing installation: FooBar 0.1
    Uninstalling FooBar:
      Successfully uninstalled FooBar
  Running setup.py install for FooBar
    TAMPERED FooBar 0.2
    
Successfully installed FooBar
Cleaning up...
[2013-09-04 15:34:29,866 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

In summary, the "unclaimed" targets role will allow for continuous release of PyPI packages, as is the case of PyPI-without-TUF today. However, unlike PyPI-without-TUF, it will protect all "unclaimed" PyPI packages from attacks by mirrors or CDNs. (An "unclaimed" PyPI package is one for which its developers have not registered their own signing keys to sign for all TUF metadata about that package.) Nevertheless, since the "unclaimed" targets role key is online to allow continuous release, any compromise of PyPI will not protect "unclaimed" targets. (We will soon see how to protect PyPI packages even against a compromise of PyPI with the "claimed" targets role.)

Now, suppose that developers of the FooBar package register their signing keys (to sign for all FooBar targets) with PyPI-with-TUF. PyPI-with-TUF will then delegate all FooBar targets from the "recently-claimed" targets role to the FooBar targets role. If a target is available in both the "recently-claimed" and "unclaimed" targets role, "recently-claimed" would be preferred over "unclaimed" to be responsible for the target:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.recently-claimed.good/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-04 18:40:56,839 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-04 18:40:56,842 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-04 18:40:56,844 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-04 18:40:56,850 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/timestamp.txt
[2013-09-04 18:40:56,871 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/release.txt
[2013-09-04 18:40:56,879 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 8c5d7651c1da355f2586ac9278374bd6313c356c3fa36d92639e370e987c4c6d
[2013-09-04 18:40:56,887 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/targets.txt
[2013-09-04 18:40:56,895 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 389f0d7308cbffb53e64662600fffcb49c67e6a56aa49d83ebc1b532d7bb1352
[2013-09-04 18:40:56,912 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/targets/recently-claimed.txt
[2013-09-04 18:40:56,916 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 24c0b132af3ba170bca9326c0c6d6a4c735c959dba3c12e93c78d703a72142a3
[2013-09-04 18:40:56,929 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/targets/recently-claimed/FooBar.txt
[2013-09-04 18:40:56,938 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: dc2311cf978804b262b2a8f68e257de1e7af888468a09c7e2bb37d3bc1886389
[2013-09-04 18:40:56,942 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/targets/simple/FooBar/index.html
[2013-09-04 18:40:56,950 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 963559934fd09b6448601718a83555a2619bc2102eed819f2ffa8b15582282c0
Downloading/unpacking FooBar from https://pypi.python.org/packages/source/F/FooBar/FooBar-0.3.tar.gz#md5=eb534887d5d531c594715bd929c6c789
[2013-09-04 18:40:57,011 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-04 18:40:57,011 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.3.tar.gz
[2013-09-04 18:40:57,012 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/metadata/timestamp.txt
[2013-09-04 18:40:57,035 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.good/targets/packages/source/F/FooBar/FooBar-0.3.tar.gz
[2013-09-04 18:40:57,042 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 44d12bb3a3f555d23aff2c3eca2f33618364b4aa566473029661e32c86eb2ca2
  Downloading FooBar-0.3.tar.gz (unknown size): 537bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Found existing installation: FooBar 0.2
    Uninstalling FooBar:
      Successfully uninstalled FooBar
  Running setup.py install for FooBar
    FooBar 0.3
    
Successfully installed FooBar
Cleaning up...
[2013-09-04 18:40:57,520 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

3. Package is promoted to recently-claimed and in good state.
4. Package is in recently-claimed in tampered state and signed by recently-claimed.
5. Package is promoted to claimed and in good state.
6. Package is in claimed in tampered state but unsigned by claimed.