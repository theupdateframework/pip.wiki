Set up the virtual environment:

```bash
$ cd  /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-with-tuf
$ source pip-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/demo2.zip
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

Now, suppose that developers of the FooBar package register their signing keys (to sign for all FooBar targets) with PyPI-with-TUF. PyPI-with-TUF will then delegate all FooBar targets from the "recently-claimed" targets role to the FooBar targets role. If a target is available in both the "recently-claimed" and "unclaimed" targets roles, "recently-claimed" would be preferred over "unclaimed" to be responsible for the target:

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

However, it is important to note that "recently-claimed" does not offer less or more security than "unclaimed". "recently-claimed" allows for the continuous release of PyPI packages for which their respective developers have registered their own package-signing keys; therefore, the signing key for "recently-claimed", too, must remain online. Here is an example of an attacker who has compromised PyPI and modifies the delegation of the FooBar package in "recently-claimed":

```bash
# POINT TO REPOSITORY WITH TAMPERED TARGETS AND TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.recently-claimed.bad/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-08 20:26:24,467 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-08 20:26:24,467 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-08 20:26:24,468 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-08 20:26:24,470 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/metadata/timestamp.txt
[2013-09-08 20:26:24,806 UTC] [tuf.download] [WARNING][_check_content_length:581@download.py] reported_length (926) < required_length (2048)
[2013-09-08 20:26:24,807 UTC] [tuf.download] [WARNING][_check_downloaded_length:648@download.py] Downloaded 926 bytes, but expected 2048 bytes. There is a difference of 1122 bytes!
[2013-09-08 20:26:24,811 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/metadata/release.txt
[2013-09-08 20:26:25,158 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 96af48fa9d37bde3fb3267dbe82c03f99f7c0008c440210141271f842a69bc89
[2013-09-08 20:26:25,180 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/metadata/targets/recently-claimed.txt
[2013-09-08 20:26:25,507 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 3395408257c72acbef647ae8bcfa401ae2023dd1e353e7696316e670ba3859e3
[2013-09-08 20:26:25,511 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/metadata/targets/recently-claimed/FooBar.txt
[2013-09-08 20:26:25,846 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: ac44b51fd9ff1fc3f433db4817699066e928e8bbc5ed7721143e1f4387cf40f2
[2013-09-08 20:26:25,850 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/targets/simple/FooBar/index.html
[2013-09-08 20:26:26,186 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 2eb643ac7286de59490ca8cb49bdbb8a443f28a6764c5738e8888355c8933565
Downloading/unpacking FooBar from https://pypi.python.org/packages/source/F/FooBar/FooBar-0.4.tar.gz#md5=5d21b9feebf2118d3e0916cbfce22176
[2013-09-08 20:26:26,219 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-08 20:26:26,220 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.4.tar.gz
[2013-09-08 20:26:26,220 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/metadata/timestamp.txt
[2013-09-08 20:26:26,526 UTC] [tuf.download] [WARNING][_check_content_length:581@download.py] reported_length (926) < required_length (2048)
[2013-09-08 20:26:26,527 UTC] [tuf.download] [WARNING][_check_downloaded_length:648@download.py] Downloaded 926 bytes, but expected 2048 bytes. There is a difference of 1122 bytes!
[2013-09-08 20:26:26,533 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.recently-claimed.bad/targets/packages/source/F/FooBar/FooBar-0.4.tar.gz
[2013-09-08 20:26:26,869 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 9e8b4cd413638d0c6bc1d8cd6dd31e5436c6781e24baf7aeb91734eeed7cb829
  Downloading FooBar-0.4.tar.gz (unknown size): 548bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Found existing installation: FooBar 0.3
    Uninstalling FooBar:
      Successfully uninstalled FooBar
  Running setup.py install for FooBar
    TAMPERED FooBar 0.4
    
Successfully installed FooBar
Cleaning up...
[2013-09-08 20:26:27,067 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

What is the point of "recently-claimed", then? It exists so that PyPI-with-TUF may continuously release packages for which developers have registered their own package-signing keys. Once in a while, PyPI-with-TUF will strongly secure the delegations in "recently-claimed" by promoting them to the "claimed" targets role.

Suppose that PyPI-with-TUF has promoted the FooBar package from "recently-claimed" to "claimed". If a target is available in the "claimed", "recently-claimed", and "unclaimed" targets roles, then "claimed" would be the most preferred role to be responsible for the target:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.claimed.good/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-08 21:22:01,056 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-08 21:22:01,056 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-08 21:22:01,057 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-08 21:22:01,059 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/timestamp.txt
[2013-09-08 21:22:01,063 UTC] [tuf.download] [WARNING][_check_content_length:581@download.py] reported_length (926) < required_length (2048)
[2013-09-08 21:22:01,066 UTC] [tuf.download] [WARNING][_check_downloaded_length:648@download.py] Downloaded 926 bytes, but expected 2048 bytes. There is a difference of 1122 bytes!
[2013-09-08 21:22:01,067 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/release.txt
[2013-09-08 21:22:01,069 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 23629bd134d1484c4127be917dfce801da1f2b31c522c0332c1c5a5eee48bfe4
[2013-09-08 21:22:01,071 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/targets.txt
[2013-09-08 21:22:01,072 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: ca46ed97dff8149c25103f2cb7b247b1acf83909aed293cb42500e6992fdf442
[2013-09-08 21:22:01,077 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/targets/claimed.txt
[2013-09-08 21:22:01,078 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 532c2b2914c082263a870609cfdc5cf7924afaee595bfddcb457c211ed7a4dbf
[2013-09-08 21:22:01,080 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/targets/claimed/FooBar.txt
[2013-09-08 21:22:01,081 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: b7d86a2186fcb2f3806fa81e2ca3304a9519de0c9c54478fce1a6e3aeec77317
[2013-09-08 21:22:01,083 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/targets/simple/FooBar/index.html
[2013-09-08 21:22:01,084 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: af29a1f8e6fe80f861f203288a1bc3ac6208bd492d9bb2704cb7ea4806e8ac1a
Downloading/unpacking FooBar from https://pypi.python.org/packages/source/F/FooBar/FooBar-0.5.tar.gz#md5=02ccbb78795c3671b7f3b856ec9a6951
[2013-09-08 21:22:01,107 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-08 21:22:01,107 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.5.tar.gz
[2013-09-08 21:22:01,107 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/metadata/timestamp.txt
[2013-09-08 21:22:01,108 UTC] [tuf.download] [WARNING][_check_content_length:581@download.py] reported_length (926) < required_length (2048)
[2013-09-08 21:22:01,108 UTC] [tuf.download] [WARNING][_check_downloaded_length:648@download.py] Downloaded 926 bytes, but expected 2048 bytes. There is a difference of 1122 bytes!
[2013-09-08 21:22:01,111 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.good/targets/packages/source/F/FooBar/FooBar-0.5.tar.gz
[2013-09-08 21:22:01,112 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 019375c677e24587688c210df7478aaa1154cbbc6c7dcc48cbaf954821596a1a
  Downloading FooBar-0.5.tar.gz (unknown size): 539bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Found existing installation: FooBar 0.4
    Uninstalling FooBar:
      Successfully uninstalled FooBar
  Running setup.py install for FooBar
    FooBar 0.5
    
Successfully installed FooBar
Cleaning up...
[2013-09-08 21:22:01,243 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

In this case, the pip-with-TUF user trusted PyPI to provide secure metadata about which package-signing keys the developers of the FooBar package intended for the package. This delegation metadata is secure because the "claimed" targets role key is *offline*.

Suppose that an attacker compromised PyPI and tampered with the TUF metadata for the FooBar package:

```bash
# POINT TO REPOSITORY WITH TAMPERED TARGETS AND TUF METADATA.
$ curl http://trishank.poly.edu/key-management/repository.claimed.bad/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-08 21:44:34,503 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-08 21:44:34,504 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-09-08 21:44:34,504 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-08 21:44:34,506 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/timestamp.txt
[2013-09-08 21:44:34,510 UTC] [tuf.download] [WARNING][_check_content_length:581@download.py] reported_length (927) < required_length (2048)
[2013-09-08 21:44:34,510 UTC] [tuf.download] [WARNING][_check_downloaded_length:648@download.py] Downloaded 927 bytes, but expected 2048 bytes. There is a difference of 1121 bytes!
[2013-09-08 21:44:34,513 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/release.txt
[2013-09-08 21:44:34,515 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 5728c49cc462e7fffc6645b2bd4c3c599903d9b0fc6f0b9ba6164b31c565dd48
[2013-09-08 21:44:34,524 UTC] [tuf.download] [INFO][_download_file:718@download.py] Downloading: http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/targets/claimed/FooBar.txt
[2013-09-08 21:44:34,526 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 4c170b79517a0784a0427c212601ddde2569246340a3d209dc1a0ffd1af1113b
[2013-09-08 21:44:34,527 UTC] [tuf.client.updater] [ERROR][__get_file:920@updater.py] Download failed from http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/targets/claimed/FooBar.txt.
Traceback (most recent call last):
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 916, in __get_file
    verify_file(file_object)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 841, in safely_verify_metadata_file
    self.__verify_metadata_file(metadata_file_object, metadata_role)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 751, in __verify_metadata_file
    raise tuf.BadSignatureError()
BadSignatureError
[2013-09-08 21:44:34,528 UTC] [tuf.client.updater] [ERROR][__get_file:930@updater.py] Failed to download targets/claimed/FooBar.txt: {u'http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/targets/claimed/FooBar.txt': BadSignatureError()}
Traceback (most recent call last):
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 916, in __get_file
    verify_file(file_object)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 841, in safely_verify_metadata_file
    self.__verify_metadata_file(metadata_file_object, metadata_role)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 751, in __verify_metadata_file
    raise tuf.BadSignatureError()
BadSignatureError
[2013-09-08 21:44:34,528 UTC] [tuf.client.updater] [ERROR][_update_metadata_if_changed:1209@updater.py] Metadata for targets/claimed/FooBar could not be updated
Cleaning up...
[2013-09-08 21:44:34,528 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Exception:
Traceback (most recent call last):
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 245, in run
    requirement_set.prepare_files(finder, force_root_egg_info=self.bundle, bundle=self.bundle)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/req.py", line 1001, in prepare_files
    req_to_install, self.upgrade)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/index.py", line 201, in find_requirement
    page = self._get_page(main_index_url, req)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/index.py", line 554, in _get_page
    return HTMLPage.get_page(link, req, cache=self.cache)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/index.py", line 671, in get_page
    resp = urlopen(url)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/__init__.py", line 332, in wrapper
    return updater.open(url, data=data)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 133, in open
    filename, headers = self.retrieve(url, data=data)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 168, in retrieve
    temporary_directory, temporary_filename = self.download_target(target_filepath)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 74, in download_target
    targets = [self.updater.target(target_filepath)]
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 2004, in target
    target = self._preorder_depth_first_walk(target_filepath)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 2070, in _preorder_depth_first_walk
    self._refresh_targets_metadata(role_name, include_delegations=False)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1763, in _refresh_targets_metadata
    self._update_metadata_if_changed(rolename)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1198, in _update_metadata_if_changed
    compression=compression)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1027, in _update_metadata
    compression=compression)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 845, in safely_get_metadata_file
    compression=compression)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 931, in __get_file
    raise tuf.NoWorkingMirrorError(file_mirror_errors)
NoWorkingMirrorError: {u'http://trishank.poly.edu/key-management/repository.claimed.bad/metadata/targets/claimed/FooBar.txt': BadSignatureError()}

Storing complete log in /home/trishank/.pip/pip.log
```

Finally, we see that the FooBar package is secure from attacks on the PyPI-with-TUF infrastructure because the "root", "targets", "targets/claimed", "targets/claimed/FooBar" keys are all offline.