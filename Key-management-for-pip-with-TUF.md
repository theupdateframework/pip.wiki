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

Now, suppose that we introduce the FooBar package on PyPI with TUF by having the "unclaimed" targets sign for it. This means that the developers of FooBar have not yet "claimed" ownership (and thus responsibility) for the package, so PyPI will use an online key to sign for all "unclaimed" targets. This is the lowest level of security for a package on PyPI with TUF: we will protect the package from being tampered by a mirror or a CDN, but we cannot protect it from being tampered by an attacker who has compromised PyPI.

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

2. Package is in unclaimed in tampered state and signed by unclaimed.
3. Package is promoted to recently-claimed and in good state.
4. Package is in recently-claimed in tampered state and signed by recently-claimed.
5. Package is promoted to claimed and in good state.
6. Package is in claimed in tampered state but unsigned by claimed.