## Set up virtualenv

```bash
$ cd /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-X.X.tar.gz
$ tar xvfz virtualenv-X.X.tar.gz
$ cd virtualenv-X.X
$ python virtualenv.py --no-site-packages pipovertuf
$ source pipovertuf/bin/activate
```

**Note**: Be sure to replace the link above to an actual [virtualenv](https://pypi.python.org/pypi/virtualenv) package!

## Install TUF

```bash
$ cd /tmp
$ curl -OL https://github.com/akonst/tuf/archive/interposition.zip
$ unzip interposition.zip
$ cd tuf-interposition
$ python setup.py install
```

## Check out the TUF-enabled pip client

```bash
$ cd /tmp
$ curl -OL https://github.com/dachshund/pip/archive/tuf.zip
$ unzip tuf.zip
$ cd pip-tuf
$ python setup.py install
$ pip install Django -v --log pip.log --no-install
[2013-03-14 21:40:23,557] [tuf.hash] [WARNING] Pycrypto hash algorithms could not be imported.  Supported libraries: ['hashlib', 'pycrypto']
[2013-03-14 21:40:23,569] [tuf.interposition] [INFO] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking Django
[2013-03-14 21:40:23,585] [tuf.interposition] [INFO] Found updater for hostname=pypi.python.org
[2013-03-14 21:40:23,587] [tuf.interposition] [INFO] Interposing for https://pypi.python.org/simple/Django/
[2013-03-14 21:40:23,587] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-14 21:40:25,066] [tuf] [INFO] Metadata 'release.txt' has changed.
[2013-03-14 21:40:25,066] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/release.txt
[2013-03-14 21:40:25,482] [tuf] [INFO] Metadata 'targets.txt' has changed.
[2013-03-14 21:40:25,483] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets.txt
[2013-03-14 21:40:25,900] [tuf] [INFO] Metadata u'targets/packages.txt' has changed.
[2013-03-14 21:40:25,901] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages.txt
[2013-03-14 21:40:26,318] [tuf] [INFO] Metadata u'targets/packages/source.txt' has changed.
[2013-03-14 21:40:26,318] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source.txt
[2013-03-14 21:40:26,734] [tuf] [INFO] Metadata u'targets/packages/source/D.txt' has changed.
[2013-03-14 21:40:26,734] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source/D.txt
[2013-03-14 21:40:27,171] [tuf] [INFO] Metadata u'targets/packages/source/D/Django.txt' has changed.
[2013-03-14 21:40:27,171] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source/D/Django.txt
[2013-03-14 21:40:27,588] [tuf] [INFO] Metadata u'targets/simple.txt' has changed.
[2013-03-14 21:40:27,589] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/simple.txt
[2013-03-14 21:40:28,024] [tuf] [INFO] Metadata u'targets/simple/Django.txt' has changed.
[2013-03-14 21:40:28,024] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/simple/Django.txt
[2013-03-14 21:40:28,439] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/simple/Django/index.html
[2013-03-14 21:40:28,857] [tuf.download] [INFO] The file's sha256 hash is correct: ca697ea11d91d393cf56f92e342ca2d04cfd81c5f5535e4ac4976ac0dcc90893
[2013-03-14 21:40:28,862] [tuf.interposition] [WARNING] No updater for hostname=www.djangoproject.com
[2013-03-14 21:40:28,862] [tuf.interposition] [WARNING] No updater or interposition for url=http://www.djangoproject.com/
[2013-03-14 21:40:28,962] [tuf.interposition] [WARNING] No updater for hostname=www.djangoproject.com
[2013-03-14 21:40:28,962] [tuf.interposition] [WARNING] No updater or interposition for url=http://www.djangoproject.com/m/bad-installer.txt
[2013-03-14 21:40:28,979] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.2.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,037] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.3.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,092] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.4.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,148] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,203] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.1.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,258] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.4.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,311] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.2.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,367] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.5.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,420] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.7.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,475] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.5.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,533] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.3.tar.gz because it is not a GET request.
[2013-03-14 21:40:29,583] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.6.tar.gz because it is not a GET request.
  Using version 1.4.5 (newest of versions: 1.4.5, 1.4.5, 1.4.4, 1.4.4, 1.4.3, 1.4.3, 1.4.2, 1.4.2, 1.4.1, 1.4.1, 1.4, 1.4, 1.3.7, 1.3.7, 1.3.6, 1.3.6, 1.3.5, 1.3.5, 1.3.4, 1.3.3, 1.3.3, 1.3.2, 1.3.2, 1.3.1, 1.3, 1.2.7, 1.2.6, 1.2.5, 1.2.4, 1.2.3, 1.2.2, 1.2.1, 1.2, 1.1.4, 1.1.3)
[2013-03-14 21:40:29,646] [tuf.interposition] [INFO] Found updater for hostname=pypi.python.org
[2013-03-14 21:40:29,646] [tuf.interposition] [INFO] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.4.5.tar.gz
[2013-03-14 21:40:29,646] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-14 21:40:30,066] [tuf] [INFO] Metadata 'release.txt' has changed.
[2013-03-14 21:40:30,066] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/release.txt
[2013-03-14 21:40:30,498] [tuf] [INFO] Metadata 'targets.txt' has changed.
[2013-03-14 21:40:30,498] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets.txt
[2013-03-14 21:40:30,923] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/packages/source/D/Django/Django-1.4.5.tar.gz
[2013-03-14 21:41:30,386] [tuf.download] [INFO] The file's sha256 hash is correct: 0e1e8c4217299672bbf9404994717fca2d8d4b7a4f7b8b3b74d413e1fda81428
  Downloading Django-1.4.5.tar.gz (unknown size): 
  Downloading from URL https://pypi.python.org/packages/source/D/Django/Django-1.4.5.tar.gz#md5=851d00905eb70e4aa6384b3b8b111fb7 (from https://pypi.python.org/simple/Django/)
...Downloading Django-1.4.5.tar.gz (unknown size): 7.7MB downloaded
  Running setup.py egg_info for package Django
    running egg_info
    creating pip-egg-info/Django.egg-info
    writing pip-egg-info/Django.egg-info/PKG-INFO
    writing top-level names to pip-egg-info/Django.egg-info/top_level.txt
    writing dependency_links to pip-egg-info/Django.egg-info/dependency_links.txt
    writing manifest file 'pip-egg-info/Django.egg-info/SOURCES.txt'
    warning: manifest_maker: standard file '-c' not found
    
    reading manifest file 'pip-egg-info/Django.egg-info/SOURCES.txt'
    reading manifest template 'MANIFEST.in'
    writing manifest file 'pip-egg-info/Django.egg-info/SOURCES.txt'
Successfully downloaded Django
```

(Note that here we overwrote the virtualenv copy of pip with our modified version of pip.)

(Shout-out: thanks to Gaetano Pressimone and friends for helping us to test these instructions!)