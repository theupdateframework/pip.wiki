# Replay and freeze attacks

## pip without TUF

Set up the virtual environment:

```bash
$ cd  /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-without-tuf
$ source pip-without-tuf/bin/activate
```

First, suppose the attackers on PyPI show you the current FooBar (0.2):

```bash
$ pip install FooBar --index-url http://trishank.poly.edu/replay/repository.current/targets/simple/
Downloading/unpacking FooBar
  Downloading FooBar-0.2.tar.gz
  Running setup.py egg_info for package FooBar
    Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.2
    Successfully installed FooBar
Cleaning up...
```

Now, when you try to upgrade FooBar, suppose the attackers on PyPI replay previous FooBar (0.1.):

```bash
$ pip install FooBar --upgrade --index-url http://trishank.poly.edu/replay/repository.previous/targets/simple/
Requirement already up-to-date: FooBar in ./pipwithouttuf/lib/python2.7/site-packages
Cleaning up...
```

Finally, when you try to upgrade FooBar, suppose the attackers on PyPI froze the current FooBar (0.2):

```bash
# Fast-forward system clock to the future.
$ sudo date --set="Jan 1 00:00:01 UTC 2014"
Tue Dec 31 19:00:01 EST 2013

$ pip install FooBar --upgrade --index-url http://trishank.poly.edu/replay/repository.current/targets/simple/
Requirement already up-to-date: FooBar in ./pip-without-tuf/lib/python2.7/site-packages
Cleaning up...

# Return system clock to a current time.
$ sudo ntpdate-debian
20 Aug 14:22:28 ntpdate[6263]: step time server 91.189.94.4 offset -11511498.693458 sec
```

## pip with TUF

Set up the virtual environment:

```bash
$ cd /tmp
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-with-tuf
$ source pip-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/path_hash_prefix.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, suppose the attackers on PyPI show you the current FooBar (0.2):

```bash
# POINT TO CURRENT REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.current/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   535  100   535    0     0   111k      0 --:--:-- --:--:-- --:--:--  261k

# INSTALL LATEST FooBar (0.2).
$ pip install FooBar
[2013-08-20 02:09:52,178 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-08-20 02:09:52,179 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-20 02:09:52,180 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-20 02:09:52,182 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//metadata/timestamp.txt
[2013-08-20 02:09:52,219 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//metadata/release.txt
[2013-08-20 02:09:52,224 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 284df265d8beb264ab362d297defec7dfe769bbf986d8e2815b5f938ef00ecf3
[2013-08-20 02:09:52,226 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//metadata/targets.txt
[2013-08-20 02:09:52,230 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 63cde24124e7c05ab96f5b738a29139e62874fdea035c6f5ed5f6a3cf05bb3ef
[2013-08-20 02:09:52,239 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//targets/simple/FooBar/index.html
[2013-08-20 02:09:52,245 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: e2ac6ad1b35cd2f37d96fb2b61eb4e78450a8819dc4b7c7c6011339859bb0d97
[2013-08-20 02:09:52,284 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-20 02:09:52,285 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-08-20 02:09:52,285 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//metadata/timestamp.txt
[2013-08-20 02:09:52,291 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current//targets/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-08-20 02:09:52,295 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 3ed07155405fdc13490334dc16a28817f970d44d4d8b4df49093a1642a59374c
  Downloading FooBar-0.2.tar.gz (unknown size): 541bytes downloaded
  Running setup.py egg_info for package FooBar
    Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.2
    Successfully installed FooBar
Cleaning up...
[2013-08-20 02:09:52,561 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
```

Now, when you try to upgrade FooBar, suppose the attackers on PyPI replay previous FooBar (0.1.):

```bash
# POINT TO PREVIOUS REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.previous/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   536  100   536    0     0   117k      0 --:--:-- --:--:-- --:--:--  261k

# ATTACKER HAS DOWNGRADED FooBar (0.1) WITH PREVIOUS, VALID METADATA. PIP WITH TUF CATCHES REPLAY.
$ pip install --upgrade FooBar
[2013-08-20 02:10:38,641 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-08-20 02:10:38,642 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-20 02:10:38,642 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-20 02:10:38,644 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.previous//metadata/timestamp.txt
Cleaning up...
[2013-08-20 02:10:38,681 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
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
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 71, in download_target
    self.updater.refresh()  # update TUF client repository metadata
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 573, in refresh
    self._update_metadata('timestamp')
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 729, in _update_metadata
    raise tuf.RepositoryError(message)
RepositoryError: u'http://trishank.poly.edu/replay/repository.previous//metadata/timestamp.txt' is older than the version currently installed.
Downloaded version: 1
Current version: 2

Storing complete log in /home/trishank/.pip/pip.log
```

Finally, when you try to upgrade FooBar, suppose the attackers on PyPI froze the current FooBar (0.2):

```bash
# POINT TO CURRENT REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.current/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   537  100   537    0     0  29262      0 --:--:-- --:--:-- --:--:--  524k

# Fast-forward system clock to the future.
$ sudo date --set="Jan 1 00:00:01 UTC 2014"
sudo: timestamp too far in the future: Dec 31 19:00:41 2013
Tue Dec 31 19:00:01 EST 2013

$ pip install --upgrade FooBar
[2014-01-01 00:00:06,632 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2014-01-01 00:00:06,633 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2014-01-01 00:00:06,633 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2014-01-01 00:00:06,635 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/timestamp.txt
Cleaning up...
[2014-01-01 00:00:06,677 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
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
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 71, in download_target
    self.updater.refresh()  # update TUF client repository metadata
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 585, in refresh
    self._ensure_not_expired(metadata_role)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 1330, in _ensure_not_expired
    raise tuf.ExpiredMetadataError(message)
ExpiredMetadataError: Metadata u'/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf-metadata/metadata/current/timestamp.txt' expired on u'2013-12-31 23:59:59 UTC'.

Storing complete log in /home/trishank/.pip/pip.log

# Return system clock to a current time.
$ sudo ntpdate-debian 
20 Aug 14:28:15 ntpdate[6324]: step time server 91.189.94.4 offset -11511129.733717 sec
```

# Arbitrary package attacks

## pip without TUF

Set up the virtual environment:

```bash
$ cd  /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.10.1.tar.gz
$ tar xvfz virtualenv-1.10.1.tar.gz
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-without-tuf
$ source pip-without-tuf/bin/activate
```

First, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index to show the hash of the tampered package:

```bash
$ pip install FooBar --index-url http://trishank.poly.edu/arbitrary-package/repository.intact-metadata/targets/simple/
Downloading/unpacking FooBar
  Downloading FooBar-0.1.tar.gz
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Running setup.py install for FooBar
    TAMPERED FooBar 0.1
    
Successfully installed FooBar
Cleaning up...
```

## pip with TUF

Set up the virtual environment:

```bash
$ cd /tmp
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages pip-with-tuf
$ source pip-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/path_hash_prefix.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index to show the hash of the tampered package. However, since they do not have the (presumed) offline "targets" keys, they do not tamper with the TUF metadata for FooBar:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/arbitrary-package/repository.current/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-08-22 17:37:34,208 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-08-22 17:37:34,210 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-22 17:37:34,210 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-22 17:37:34,212 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/timestamp.txt
[2013-08-22 17:37:34,298 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/release.txt
[2013-08-22 17:37:34,320 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 982580753282b611078946489a3775dc3643fd9538bf466eacb5994fe05c1dad
[2013-08-22 17:37:34,324 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/targets.txt
[2013-08-22 17:37:34,347 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: a4fc8a9174d862f54a5b1c86835c4d2d1bd13d5ee275cb363a6b0bf8d18caa98
[2013-08-22 17:37:34,360 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html
[2013-08-22 17:37:34,384 UTC] [tuf.download] [ERROR][download_url_to_tempfileobj:414@download.py] Hashes do not match. Expected 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c got 8f387cb0c77f560bfe140ed10edd989b93eededdafb4dec90bd2ce92e9f3587d
[2013-08-22 17:37:34,384 UTC] [tuf] [WARNING][download_target:2086@updater.py] Download failed from http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html.
Cleaning up...
[2013-08-22 17:37:34,385 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Exception:
Traceback (most recent call last):
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 245, in run
    requirement_set.prepare_files(finder, force_root_egg_info=self.bundle, bundle=self.bundle)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/req.py", line 1085, in prepare_files
    url = finder.find_requirement(req_to_install, upgrade=self.upgrade)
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
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 80, in download_target
    self.updater.download_target(updated_target, destination_directory)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 2091, in download_target
    raise tuf.DownloadError('No download locations known.')
DownloadError: No download locations known.

Storing complete log in /home/trishank/.pip/pip.log
```

Now, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index to show the hash of the tampered package. Furthermore, they do have the online (for automation purposes) "timestamp" and "release" keys, and a new release is timestamped. Even though they do not have the (presumed) offline "targets" keys, they do tamper anyway with the "targets" TUF metadata for FooBar:

```bash
# POINT TO UPDATED REPOSITORY WITH TAMPERED TUF METADATA.
$ curl http://trishank.poly.edu/arbitrary-package/repository.next/tuf.interposition.json -o pip-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-08-22 17:38:12,022 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-08-22 17:38:12,024 UTC] [tuf.interposition] [INFO][info:39@utility.py] Found updater for hostname=pypi.python.org
[2013-08-22 17:38:12,024 UTC] [tuf.interposition] [INFO][info:39@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-08-22 17:38:12,027 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/timestamp.txt
[2013-08-22 17:38:12,043 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/release.txt
[2013-08-22 17:38:12,048 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 1bd54ba98acca8a2a87d846221700b247de18742da97ba37c34e1cd48907dda4
[2013-08-22 17:38:12,050 UTC] [tuf.download] [INFO][download_url_to_tempfileobj:362@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt
[2013-08-22 17:38:12,055 UTC] [tuf.download] [INFO][_check_hashes:221@download.py] The file's sha256 hash is correct: 4ef2435082a8ef13b4f42ccff329188aa7d6defeca81729e3f2d140ce91aba2a
[2013-08-22 17:38:12,056 UTC] [tuf] [WARNING][_update_metadata:698@updater.py] Bad signature on http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt.
[2013-08-22 17:38:12,056 UTC] [tuf] [ERROR][_update_metadata:706@updater.py] Unable to update 'targets.txt'.
Cleaning up...
[2013-08-22 17:38:12,057 UTC] [tuf.interposition] [INFO][info:39@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Exception:
Traceback (most recent call last):
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 245, in run
    requirement_set.prepare_files(finder, force_root_egg_info=self.bundle, bundle=self.bundle)
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/pip/req.py", line 1085, in prepare_files
    url = finder.find_requirement(req_to_install, upgrade=self.upgrade)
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
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/interposition/updater.py", line 71, in download_target
    self.updater.refresh()  # update TUF client repository metadata
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 579, in refresh
    self._update_metadata_if_changed('targets')
  File "/tmp/pip-with-tuf/local/lib/python2.7/site-packages/tuf/client/updater.py", line 901, in _update_metadata_if_changed
    raise tuf.MetadataNotAvailableError(message+str(e))
MetadataNotAvailableError: Metadata for 'targets' could not be updated: Unable to update 'targets.txt'.

Storing complete log in /home/trishank/.pip/pip.log
```