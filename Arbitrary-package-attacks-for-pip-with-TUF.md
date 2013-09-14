Set up the virtual environment:

```bash
$ cd /tmp
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages arbitrary-package-with-tuf
$ source arbitrary-package-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/demo2.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index with the correct hash of the tampered package. However, since they do not have the (presumed) offline "targets" keys, they do not tamper with the TUF metadata for FooBar:

```bash
# POINT TO REPOSITORY WITH INTACT TUF METADATA.
$ curl http://trishank.poly.edu/arbitrary-package/repository.current/tuf.interposition.json -o arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-09-14 04:38:11,634 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-09-14 04:38:11,635 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 04:38:11,636 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 04:38:11,638 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/timestamp.txt
[2013-09-14 04:38:11,642 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 04:38:11,642 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 04:38:11,645 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/release.txt
[2013-09-14 04:38:11,646 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 9d9d675c0813a536ebee73df73c0d2330bbfe263329c03458edb9946e3c6fc6b
[2013-09-14 04:38:11,648 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/metadata/targets.txt
[2013-09-14 04:38:11,650 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 3ec9e73834b96c3b867f743b96c4b3020cd4f54edefb31ab72f167b84ed260b5
[2013-09-14 04:38:11,657 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html
[2013-09-14 04:38:11,658 UTC] [tuf.client.updater] [ERROR][__get_file:1024@updater.py] Update failed from http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html.
BadHashError
[2013-09-14 04:38:11,658 UTC] [tuf.client.updater] [ERROR][__get_file:1034@updater.py] Failed to update simple/FooBar/index.html from all mirrors: {u'http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html': BadHashError(u'Hashes do not match! Expected 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c got 8f387cb0c77f560bfe140ed10edd989b93eededdafb4dec90bd2ce92e9f3587d',)}
BadHashError
[2013-09-14 04:38:11,659 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
Exception:
Traceback (most recent call last):
  File "/tmp/arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 272, in run
    sys.exit('TUF stopped the update due to an error: '+str(error))
SystemExit: TUF stopped the update due to an error: {u'http://trishank.poly.edu/arbitrary-package/repository.current/targets/simple/FooBar/index.html': BadHashError(u'Hashes do not match! Expected 35b9732ec8c575104e5b9d34bf59323707addc2d25322220e0a9ae8bba5f054c got 8f387cb0c77f560bfe140ed10edd989b93eededdafb4dec90bd2ce92e9f3587d',)}

Storing complete log in /home/trishank/.pip/pip.log
```

Now, suppose the attackers on PyPI tamper with the FooBar 0.1 package, and update the FooBar simple index with the correct hash of the tampered package. Furthermore, they do have the online (for automation purposes) "timestamp" and "release" keys, and a new release is timestamped. Even though they do not have the (presumed) offline "targets" keys, they do tamper anyway with the "targets" TUF metadata for FooBar:

```bash
# POINT TO UPDATED REPOSITORY WITH TAMPERED TUF METADATA.
$ curl http://trishank.poly.edu/arbitrary-package/repository.next/tuf.interposition.json -o arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

$ pip install FooBar
[2013-09-14 04:39:59,461 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-09-14 04:39:59,463 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 04:39:59,463 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 04:39:59,465 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/timestamp.txt
[2013-09-14 04:39:59,469 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 04:39:59,470 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 04:39:59,472 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/release.txt
[2013-09-14 04:39:59,474 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 64f3749a07fc2cd1f5e8f1f911a3e12167db3b1e3ef03f489e9601f4c6485272
[2013-09-14 04:39:59,476 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt
[2013-09-14 04:39:59,477 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 66f335842e2f734fe3ffb923c8f5a192bc0eab636ca479f48d6fecc249bf8690
[2013-09-14 04:39:59,478 UTC] [tuf.client.updater] [ERROR][__get_file:1024@updater.py] Update failed from http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt.
BadSignatureError
[2013-09-14 04:39:59,479 UTC] [tuf.client.updater] [ERROR][__get_file:1034@updater.py] Failed to update targets.txt from all mirrors: {u'http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt': BadSignatureError()}
BadSignatureError
[2013-09-14 04:39:59,479 UTC] [tuf.client.updater] [ERROR][_update_metadata_if_changed:1319@updater.py] Metadata for targets could not be updated
[2013-09-14 04:39:59,479 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
Exception:
Traceback (most recent call last):
  File "/tmp/arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/arbitrary-package-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 272, in run
    sys.exit('TUF stopped the update due to an error: '+str(error))
SystemExit: TUF stopped the update due to an error: {u'http://trishank.poly.edu/arbitrary-package/repository.next/metadata/targets.txt': BadSignatureError()}

Storing complete log in /home/trishank/.pip/pip.log
```

Developers must take care to ensure that their target-signing keys are properly secured. Ideally, target-signing keys should be stored offline and isolated from each other, and a sufficiently high number of these keys should be required as a threshold for signing targets metadata.