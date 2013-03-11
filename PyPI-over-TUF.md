## Set up a virtual environment

```bash
$ cd /tmp
$ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-X.X.tar.gz
$ tar xvfz virtualenv-X.X.tar.gz
$ cd virtualenv-X.X
$ python virtualenv.py --no-site-packages pypiovertuf
$ source pypiovertuf/bin/activate
```

For more details, please visit [virtualenv](https://pypi.python.org/pypi/virtualenv).

## Mirror PyPI

```bash
$ cd /tmp
$ mkdir pypi.python.org
$ cd pypi.python.org
$ pip install pep381client
$ pep381run .
```

At some point, `/tmp/pypi.python.org/web/` should contain what you need to serve your own PyPI mirror over the web.

## Install TUF

```bash
$ cd /tmp
$ git clone https://github.com/akonst/tuf.git
$ git branch interposition
$ cd tuf
$ python setup.py install
```

## A TUF version of PyPI

```bash
$ cd /tmp
$ mkdir pypi.updateframework.com
```

TODO:
- quickstart.py
- signercli.py