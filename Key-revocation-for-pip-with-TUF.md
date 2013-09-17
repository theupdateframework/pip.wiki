Set up the virtual environment:

```bash
$ cd  /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages key-revocation-with-tuf
$ source key-revocation-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/demo2.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, let us download the current FooBar package. Assume that the FooBar package developer has not been compromised:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.previous/tuf.interposition.json -o key-revocation-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-09-14 06:10:48,426 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-09-14 06:10:48,428 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 06:10:48,428 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 06:10:48,430 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/timestamp.txt
[2013-09-14 06:10:48,434 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 06:10:48,434 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 06:10:48,437 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/release.txt
[2013-09-14 06:10:48,438 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: f7f1782b0075a7b10e7d20a30ff84e6b7932e3b7c6897d48ebd9672d340bfae2
[2013-09-14 06:10:48,440 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/targets.txt
[2013-09-14 06:10:48,441 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 598ac3c5adbee982e862cd56dcafd59059587f8f76f010437894aa38a2c4ef43
[2013-09-14 06:10:48,448 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/targets/FooBar.txt
[2013-09-14 06:10:48,450 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 27539cc6f5d9d60fbf16f6aec7a8422aa23952884e865620480db3a13f224197
[2013-09-14 06:10:48,455 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/targets/simple/FooBar/index.html
[2013-09-14 06:10:48,457 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c
[2013-09-14 06:10:48,481 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 06:10:48,481 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-09-14 06:10:48,481 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/metadata/timestamp.txt
[2013-09-14 06:10:48,482 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 06:10:48,482 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 06:10:48,486 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.previous/targets/packages/source/F/FooBar/FooBar-0.1.tar.gz
[2013-09-14 06:10:48,487 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 61625f9ddd7a4435dfcb9d66b7e96416f86acf3c450967f69415de0de6848063
  Downloading FooBar-0.1.tar.gz (unknown size): 539bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.1
    
Successfully installed FooBar
[2013-09-14 06:10:48,614 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
```

Now, suppose that the FooBar package developer has been compromised, but that he does not know it. He does not release any new FooBar package, but he practices the good security principle of replacing his old FooBar-package-signing key with a new one. This is what the user who previously installed the FooBar package would see:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.current/tuf.interposition.json -o key-revocation-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-14 06:11:37,989 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-14 06:11:37,989 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 06:11:37,990 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 06:11:37,991 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/timestamp.txt
[2013-09-14 06:11:37,996 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 06:11:37,996 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 06:11:37,999 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/release.txt
[2013-09-14 06:11:38,000 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: b36125d69c3314e0386e5bea006effaf11fee4ea7a54aa85cf7a3b7706b625ce
[2013-09-14 06:11:38,003 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/targets.txt
[2013-09-14 06:11:38,004 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: e638f2b0077befcfea4498c104d38f62f34ee2b1df0111a99fc3b75dcdce24e9
[2013-09-14 06:11:38,008 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/targets/FooBar.txt
[2013-09-14 06:11:38,009 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: a0002c074c3345baa24f4e4e0f2ace5776c6d4b896730b174692727fe1da616c
[2013-09-14 06:11:38,011 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/targets/simple/FooBar/index.html
[2013-09-14 06:11:38,013 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c
Requirement already up-to-date: FooBar in ./key-revocation-with-tuf/lib/python2.7/site-packages
[2013-09-14 06:11:38,036 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
```

Sure enough, there is no new (benign) package, but we make note of the new key. Now, suppose that the hacker who had compromised the FooBar package developer and has the revoked key tries to release a malicious FooBar package in his place:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.next/tuf.interposition.json -o key-revocation-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-09-14 06:23:44,297 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-14 06:23:44,298 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 06:23:44,298 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 06:23:44,300 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/timestamp.txt
[2013-09-14 06:23:44,304 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 06:23:44,304 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 06:23:44,307 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/release.txt
[2013-09-14 06:23:44,309 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 2612f225eb30be640764debd9f998d989426c44ddb666b19d1b1a5ad905ea80f
[2013-09-14 06:23:44,313 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt
[2013-09-14 06:23:44,314 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: e0aaffcbd06c499fef8615e2fe07c0f2170a43a4fb97a83910e720034160a00d
[2013-09-14 06:23:44,317 UTC] [tuf.client.updater] [ERROR][__get_file:1024@updater.py] Update failed from http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt.
BadSignatureError
[2013-09-14 06:23:44,317 UTC] [tuf.client.updater] [ERROR][__get_file:1034@updater.py] Failed to update targets/FooBar.txt from all mirrors: {u'http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt': BadSignatureError()}
BadSignatureError
[2013-09-14 06:23:44,317 UTC] [tuf.client.updater] [ERROR][_update_metadata_if_changed:1319@updater.py] Metadata for targets/FooBar could not be updated
[2013-09-14 06:23:44,317 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
Exception:
Traceback (most recent call last):
  File "/tmp/key-revocation-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/key-revocation-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 272, in run
    sys.exit('TUF stopped the update due to an error: '+str(error))
SystemExit: TUF stopped the update due to an error: {u'http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt': BadSignatureError()}

Storing complete log in /home/trishank/.pip/pip.log
```

This FooBar metadata, which signs for malicious FooBar packages, has been signed for only by the revoked key stolen by the hacker. However, (assuming the good security practice of keeping the targets role key offline), the FooBar package metadata is now trusted to be signed for by a new key (unbeknownst to the hacker who is now no longer privy to the secrets of the FooBar package developer) belonging to the actual FooBar package developer. Therefore, any attempt to sign for metadata with an inappropriate key will be noticed and no attempt is made to upgrade to malicious FooBar packages not signed for by the actual FooBar package developer. Compare this with the situation where [pip or PyPI works without TUF](Key-revocation-for-pip-without-TUF).