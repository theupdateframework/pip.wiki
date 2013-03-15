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
[2013-03-14 21:27:16,618] [tuf.hash] [WARNING] Pycrypto hash algorithms could not be imported.  Supported libraries: ['hashlib', 'pycrypto']
[2013-03-14 21:27:16,630] [tuf.interposition] [INFO] Updater added for Configuration(netloc=pypi.python.org:80).
Downloading/unpacking Django
[2013-03-14 21:27:16,645] [tuf.interposition] [INFO] Found updater for hostname=pypi.python.org
[2013-03-14 21:27:16,647] [tuf.interposition] [INFO] Interposing for https://pypi.python.org/simple/Django/
[2013-03-14 21:27:16,647] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-14 21:27:17,074] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/simple/Django/index.html
[2013-03-14 21:27:17,490] [tuf.download] [INFO] The file's sha256 hash is correct: ca697ea11d91d393cf56f92e342ca2d04cfd81c5f5535e4ac4976ac0dcc90893
[2013-03-14 21:27:17,495] [tuf.interposition] [WARNING] No updater for hostname=www.djangoproject.com
[2013-03-14 21:27:17,495] [tuf.interposition] [WARNING] No updater or interposition for url=http://www.djangoproject.com/
[2013-03-14 21:27:17,595] [tuf.interposition] [WARNING] No updater for hostname=www.djangoproject.com
[2013-03-14 21:27:17,595] [tuf.interposition] [WARNING] No updater or interposition for url=http://www.djangoproject.com/m/bad-installer.txt
[2013-03-14 21:27:17,612] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.2.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,667] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.3.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,716] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.4.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,770] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,836] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.1.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,892] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.4.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,948] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.2.tar.gz because it is not a GET request.
[2013-03-14 21:27:17,995] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.5.tar.gz because it is not a GET request.
[2013-03-14 21:27:18,051] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.7.tar.gz because it is not a GET request.
[2013-03-14 21:27:18,103] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.5.tar.gz because it is not a GET request.
[2013-03-14 21:27:18,159] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.4/Django-1.4.3.tar.gz because it is not a GET request.
[2013-03-14 21:27:18,226] [tuf.interposition] [WARNING] Skipping HEAD request to https://www.djangoproject.com/m/releases/1.3/Django-1.3.6.tar.gz because it is not a GET request.
  Using version 1.4.5 (newest of versions: 1.4.5, 1.4.5, 1.4.4, 1.4.4, 1.4.3, 1.4.3, 1.4.2, 1.4.2, 1.4.1, 1.4.1, 1.4, 1.4, 1.3.7, 1.3.7, 1.3.6, 1.3.6, 1.3.5, 1.3.5, 1.3.4, 1.3.3, 1.3.3, 1.3.2, 1.3.2, 1.3.1, 1.3, 1.2.7, 1.2.6, 1.2.5, 1.2.4, 1.2.3, 1.2.2, 1.2.1, 1.2, 1.1.4, 1.1.3)
[2013-03-14 21:27:18,289] [tuf.interposition] [INFO] Found updater for hostname=pypi.python.org
[2013-03-14 21:27:18,290] [tuf.interposition] [INFO] Interposing for https://pypi.python.org/packages/source/D/Django/Django-1.4.5.tar.gz
[2013-03-14 21:27:18,290] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/metadata/timestamp.txt
[2013-03-14 21:27:18,726] [tuf.download] [INFO] Downloading: https://updateframework.com/pypi/repository/targets/packages/source/D/Django/Django-1.4.5.tar.gz
[2013-03-14 21:28:31,644] [tuf.download] [INFO] The file's sha256 hash is correct: 0e1e8c4217299672bbf9404994717fca2d8d4b7a4f7b8b3b74d413e1fda81428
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