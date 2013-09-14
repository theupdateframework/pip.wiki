Set up the virtual environment:

```bash
$ cd /tmp
$ python virtualenv-1.10.1/virtualenv.py --no-site-packages replay-with-tuf
$ source replay-with-tuf/bin/activate
$ pip install --upgrade https://github.com/theupdateframework/tuf/archive/demo2.zip
$ pip install --upgrade https://github.com/theupdateframework/pip/archive/trishank.poly.edu.zip
```

First, suppose the attackers on PyPI show you the current FooBar (0.2):

```bash
# POINT TO CURRENT REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.current/tuf.interposition.json -o replay-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

# INSTALL LATEST FooBar (0.2).
$ pip install FooBar
[2013-09-14 03:16:14,631 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking FooBar
[2013-09-14 03:16:14,633 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 03:16:14,633 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 03:16:14,635 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/timestamp.txt
[2013-09-14 03:16:14,639 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 03:16:14,640 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 03:16:14,643 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/release.txt
[2013-09-14 03:16:14,644 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: f59e5de880130eae0e3da70b229406cb9981db5a06dfb9a4fde7ceea5409410a
[2013-09-14 03:16:14,646 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/targets.txt
[2013-09-14 03:16:14,647 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 4bb84b72332d2ea288703da936cf7fae5620c9c9d3b7343ef5137c98e1159f3e
[2013-09-14 03:16:14,651 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/targets/simple/FooBar/index.html
[2013-09-14 03:16:14,652 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: e2ac6ad1b35cd2f37d96fb2b61eb4e78450a8819dc4b7c7c6011339859bb0d97
[2013-09-14 03:16:14,674 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 03:16:14,675 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-09-14 03:16:14,675 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/timestamp.txt
[2013-09-14 03:16:14,676 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 03:16:14,676 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 03:16:14,679 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/targets/packages/source/F/FooBar/FooBar-0.2.tar.gz
[2013-09-14 03:16:14,680 UTC] [tuf.client.updater] [INFO][__check_hashes:633@updater.py] The file's sha256 hash is correct: 3ed07155405fdc13490334dc16a28817f970d44d4d8b4df49093a1642a59374c
  Downloading FooBar-0.2.tar.gz (unknown size): 541bytes downloaded
  Running setup.py egg_info for package FooBar
    
Installing collected packages: FooBar
  Running setup.py install for FooBar
    FooBar 0.2
    
Successfully installed FooBar
[2013-09-14 03:16:14,805 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
```

Now, when you try to upgrade FooBar, suppose the attackers on PyPI replay previous FooBar (0.1.):

```bash
# POINT TO PREVIOUS REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.previous/tuf.interposition.json -o replay-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

# ATTACKER HAS DOWNGRADED FooBar (0.1) WITH PREVIOUS, VALID METADATA. PIP WITH TUF CATCHES REPLAY.
$ pip install --upgrade FooBar
[2013-09-14 03:43:19,674 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2013-09-14 03:43:19,675 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2013-09-14 03:43:19,675 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2013-09-14 03:43:19,677 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.previous/metadata/timestamp.txt
[2013-09-14 03:43:19,681 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2013-09-14 03:43:19,682 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2013-09-14 03:43:19,682 UTC] [tuf.client.updater] [ERROR][__get_file:1024@updater.py] Download failed from http://trishank.poly.edu/replay/repository.previous/metadata/timestamp.txt.
ReplayedMetadataError
[2013-09-14 03:43:19,682 UTC] [tuf.client.updater] [ERROR][__get_file:1034@updater.py] Failed to download timestamp.txt: {u'http://trishank.poly.edu/replay/repository.previous/metadata/timestamp.txt': ReplayedMetadataError()}
ReplayedMetadataError
[2013-09-14 03:43:19,683 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
Exception:
Traceback (most recent call last):
  File "/tmp/replay-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/replay-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 272, in run
    sys.exit('TUF stopped the update due to an error: '+str(error))
SystemExit: TUF stopped the update due to an error: {u'http://trishank.poly.edu/replay/repository.previous/metadata/timestamp.txt': ReplayedMetadataError()}

Storing complete log in /home/trishank/.pip/pip.log
```

Finally, when you try to upgrade FooBar, suppose the attackers on PyPI froze the current FooBar (0.2):

```bash
# POINT TO CURRENT REPOSITORY STATE.
$ curl http://trishank.poly.edu/replay/repository.current/tuf.interposition.json -o replay-with-tuf/local/lib/python2.7/site-packages/pip/tuf.interposition.json

# Fast-forward system clock to the future.
$ sudo date --set="Sep 1 01:54:38 UTC 2014"

$ pip install --upgrade FooBar
[2014-09-01 01:54:56,330 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater added for Configuration(netloc=pypi.python.org:80).
[2014-09-01 01:54:56,330 UTC] [tuf.interposition] [INFO][info:38@utility.py] Found updater for hostname=pypi.python.org
[2014-09-01 01:54:56,331 UTC] [tuf.interposition] [INFO][info:38@utility.py] Interposing for https://pypi.python.org/simple/FooBar/
[2014-09-01 01:54:56,333 UTC] [tuf.download] [INFO][_download_file:726@download.py] Downloading: http://trishank.poly.edu/replay/repository.current/metadata/timestamp.txt
[2014-09-01 01:54:56,337 UTC] [tuf.download] [WARNING][_check_content_length:589@download.py] reported_length (1198) < required_length (2048)
[2014-09-01 01:54:56,337 UTC] [tuf.download] [WARNING][_check_downloaded_length:656@download.py] Downloaded 1198 bytes, but expected 2048 bytes. There is a difference of 850 bytes!
[2014-09-01 01:54:56,342 UTC] [tuf.interposition] [INFO][info:38@utility.py] Updater removed for Configuration(netloc=pypi.python.org:80).
Cleaning up...
Exception:
Traceback (most recent call last):
  File "/tmp/replay-with-tuf/local/lib/python2.7/site-packages/pip/basecommand.py", line 134, in main
    status = self.run(options, args)
  File "/tmp/replay-with-tuf/local/lib/python2.7/site-packages/pip/commands/install.py", line 272, in run
    sys.exit('TUF stopped the update due to an error: '+str(error))
SystemExit: TUF stopped the update due to an error: Metadata u'/tmp/replay-with-tuf/local/lib/python2.7/site-packages/pip/tuf-metadata/metadata/current/timestamp.txt' expired on u'2014-09-01 01:54:37 UTC'.

Storing complete log in /home/trishank/.pip/pip.log

# Return system clock to a current time.
$ sudo ntpdate-debian 
```