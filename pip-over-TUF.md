## Set up virtualenv

```bash
$ cd /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-X.X.tar.gz
$ tar xvfz virtualenv-X.X.tar.gz
$ cd virtualenv-X.X
$ python virtualenv.py --no-site-packages pipovertuf
$ source pipovertuf/bin/activate
```

For more details, please visit [virtualenv](https://pypi.python.org/pypi/virtualenv).

## Install TUF

```bash
$ cd /tmp
$ git clone https://github.com/akonst/tuf.git
$ cd tuf
$ git checkout interposition
$ python setup.py install
```

## Check out the TUF-enabled pip client

```bash
$ cd /tmp
$ git clone https://github.com/dachshund/pip.git
$ cd pip
$ git checkout tuf
$ python setup.py install
$ pip install Django -v --log pip.log --no-install
No handlers could be found for logger "tuf.hash"
Downloading/unpacking Django
[2013-03-13 01:47:15,857] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-13 01:47:16,278] [tuf] [INFO] Metadata 'release.txt' has changed.
[2013-03-13 01:47:16,278] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/release.txt
[2013-03-13 01:47:16,692] [tuf] [INFO] Metadata 'targets.txt' has changed.
[2013-03-13 01:47:16,693] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets.txt
[2013-03-13 01:47:17,111] [tuf] [INFO] Metadata u'targets/packages.txt' has changed.
[2013-03-13 01:47:17,111] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages.txt
[2013-03-13 01:47:17,523] [tuf] [INFO] Metadata u'targets/packages/source.txt' has changed.
[2013-03-13 01:47:17,523] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source.txt
[2013-03-13 01:47:17,941] [tuf] [INFO] Metadata u'targets/packages/source/D.txt' has changed.
[2013-03-13 01:47:17,941] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source/D.txt
[2013-03-13 01:47:18,360] [tuf] [INFO] Metadata u'targets/packages/source/D/Django.txt' has changed.
[2013-03-13 01:47:18,360] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/packages/source/D/Django.txt
[2013-03-13 01:47:18,792] [tuf] [INFO] Metadata u'targets/simple.txt' has changed.
[2013-03-13 01:47:18,793] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/simple.txt
[2013-03-13 01:47:19,212] [tuf] [INFO] Metadata u'targets/simple/Django.txt' has changed.
[2013-03-13 01:47:19,212] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets/simple/Django.txt
[2013-03-13 01:47:19,641] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/simple/Django/index.html
[2013-03-13 01:47:20,054] [tuf.download] [INFO] The file's sha256 hash is correct: ca697ea11d91d393cf56f92e342ca2d04cfd81c5f5535e4ac4976ac0dcc90893
  Using version 1.4.5 (newest of versions: 1.4.5, 1.4.5, 1.4.4, 1.4.4, 1.4.3, 1.4.3, 1.4.2, 1.4.2, 1.4.1, 1.4.1, 1.4, 1.4, 1.3.7, 1.3.7, 1.3.6, 1.3.6, 1.3.5, 1.3.5, 1.3.4, 1.3.3, 1.3.3, 1.3.2, 1.3.2, 1.3.1, 1.3, 1.2.7, 1.2.6, 1.2.5, 1.2.4, 1.2.3, 1.2.2, 1.2.1, 1.2, 1.1.4, 1.1.3)
[2013-03-13 01:47:20,823] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-13 01:47:21,237] [tuf] [INFO] Metadata 'release.txt' has changed.
[2013-03-13 01:47:21,238] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/release.txt
[2013-03-13 01:47:21,655] [tuf] [INFO] Metadata 'targets.txt' has changed.
[2013-03-13 01:47:21,655] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/targets.txt
[2013-03-13 01:47:22,073] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/packages/source/D/Django/Django-1.4.5.tar.gz
[2013-03-13 01:48:33,262] [tuf.download] [INFO] The file's sha256 hash is correct: 0e1e8c4217299672bbf9404994717fca2d8d4b7a4f7b8b3b74d413e1fda81428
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

(Shout-out: thanks to Gaetano Pressimone for helping us to test these instructions!)