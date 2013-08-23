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

Now, we revoke the previous key for FooBar, and delegate all FooBar keys to a new key instead. The FooBar metadata is signed by only the new key, and not the revoked key. (It would not be a problem for the revoked key to sign FooBar metadata; TUF would only try to look for signatures by the correct keys.) Then, we try upgrading FooBar:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.current/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-08-23 19:10:03,983 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-08-23 19:10:03,983 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-23 19:10:03,984 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-23 19:10:03,986 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/timestamp.txt
[2013-08-23 19:10:03,999 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/release.txt
[2013-08-23 19:10:04,002 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 8ade14b3df0017f423a1a9eb8d29fda4c2ca60abf8c9cc6146f1f08c43b12729
[2013-08-23 19:10:04,004 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/targets.txt
[2013-08-23 19:10:04,009 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 87ae6909ad74c30f0b3f2f22ca98657ccbe0839f91b9d7566555028270f4c71f
[2013-08-23 19:10:04,021 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/metadata/targets/FooBar.txt
[2013-08-23 19:10:04,026 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: f665f33f29d4fda47835d10b1e08b0d3dbcd9005e4d37fbd5778668f7f46881d
[2013-08-23 19:10:04,028 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.current/targets/simple/FooBar/index.html
[2013-08-23 19:10:04,032 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c
Requirement already up-to-date: FooBar in ./pip-with-tuf/lib/python2.7/site-packages
Cleaning up...
[2013-08-23 19:10:04,066 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

The FooBar simple index and packages have not changed, so the package is not updated, but the new FooBar metadata is accepted with the new key.

Finally, suppose that only the revoked key tries to sign for FooBar. We then try upgrading FooBar:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/key-revocation/repository.next/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install --upgrade FooBar
[2013-08-23 19:11:42,639 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-08-23 19:11:42,639 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-23 19:11:42,639 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-23 19:11:42,642 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/timestamp.txt
[2013-08-23 19:11:42,659 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/release.txt
[2013-08-23 19:11:42,665 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 3103713bdc9b53d985127ebe5afbe918a1c7438cfe9b0f767e1fec7af11ca0f5
[2013-08-23 19:11:42,678 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt
[2013-08-23 19:11:42,685 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: ce86979ac6f119d7524e06cfe046b8900165a4d1b21ab9cbbae49e3f604ba306
[2013-08-23 19:11:42,687 UTC] [tuf] [WARNING][_update_metadata:698@updater.py] Bad signature on http://trishank.poly.edu/key-revocation/repository.next/metadata/targets/FooBar.txt.
[2013-08-23 19:11:42,687 UTC] [tuf] [ERROR][_update_metadata:706@updater.py] Unable to update u'targets/FooBar.txt'.
Cleaning up...
[2013-08-23 19:11:42,688 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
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
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1621, in target
    target = self._preorder_depth_first_walk(target_filepath)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1688, in _preorder_depth_first_walk
    self._refresh_targets_metadata(role_name, include_delegations=False)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1456, in _refresh_targets_metadata
    self._update_metadata_if_changed(rolename)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 901, in _update_metadata_if_changed
    raise tuf.MetadataNotAvailableError(message+str(e))
MetadataNotAvailableError: Metadata for u'targets/FooBar' could not be updated: Unable to update u'targets/FooBar.txt'.

Storing complete log in /home/trishank/.pip/pip.log
```

This FooBar metadata, which has only been signed by the revoked key and not the new key, is correctly rejected; therefore, no attempt is made to upgrade the FooBar package.