## Set up virtualenv

```bash
$ cd /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-X.X.tar.gz
$ tar xvfz virtualenv-X.X.tar.gz
$ cd virtualenv-X.X
$ python virtualenv.py --no-site-packages virtualtuf
$ source virtualtuf/bin/activate
```

For more details, please visit [virtualenv](https://pypi.python.org/pypi/virtualenv).

## Set up PyPI mirror

```bash
$ cd /tmp
$ mkdir mirror
$ cd mirror
$ pip install pep381client
$ pep381run .
```

At some point, `/tmp/pypi-mirror/web/` should contain what you need to serve your own PyPI mirror over the web.

## Install TUF

```bash
$ cd /tmp
$ git clone https://github.com/akonst/tuf.git
$ git branch interposition
$ cd tuf
$ python setup.py install
```

## Check out the TUF-enabled pip client

```bash
$ cd /tmp
$ git clone https://github.com/dachshund/pip.git
$ cd pip
$ python setup.py install
$ pip install Django -v --log pip.log --no-install
```

(Note that here we overwrote the virtualenv copy of pip with our modified version of pip.)