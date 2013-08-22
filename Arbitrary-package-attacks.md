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

First, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index with the correct hash of the tampered package:

```bash
$ pip install FooBar --index-url http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/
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

First, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index with the correct hash of the tampered package. However, since they do not have the (presumed) offline "targets" keys, they do not tamper with the TUF metadata for FooBar:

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

Now, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index with the correct hash of the tampered package. Furthermore, they do have the online (for automation purposes) "timestamp" and "release" keys, and a new release is timestamped. Even though they do not have the (presumed) offline "targets" keys, they do tamper anyway with the "targets" TUF metadata for FooBar:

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