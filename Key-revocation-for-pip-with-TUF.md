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

First, let us downloaded the current FooBar package from a delegated role with a trusted key:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.previous/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-08-23 19:07:48,661 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-08-23 19:07:48,663 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-23 19:07:48,663 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-23 19:07:48,666 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/timestamp.txt
[2013-08-23 19:07:48,679 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/release.txt
[2013-08-23 19:07:48,682 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 356f06ad4e171000a4350d5960e666ab9b10e0216c325a87a3779f66fc783678
[2013-08-23 19:07:48,684 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/targets.txt
[2013-08-23 19:07:48,688 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 8fb6a63af3f1051ddf00471cfee1770facb8bb1145acabc79db9f820a32023df
[2013-08-23 19:07:48,700 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/targets/FooBar.txt
[2013-08-23 19:07:48,704 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 17cb61b02cd89e1d90e462ec34b788624abaf3838c69505e7ba44cea1146d844
[2013-08-23 19:07:48,707 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/targets/simple/FooBar/index.html
[2013-08-23 19:07:48,710 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c
[2013-08-23 19:07:48,745 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-23 19:07:48,745 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-08-23 19:07:48,745 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/timestamp.txt
[2013-08-23 19:07:48,752 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/targets/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-08-23 19:07:48,756 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 61625f9ddd7a4435dfcb9d66b7e96416f86acf3c450967f69415de0de6848063
  Downloading FooBar-0.1.tar.gz (unknown size): 539bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.1
    
Successfully installed FooBar
Cleaning up...
[2013-08-23 19:07:49,024 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```