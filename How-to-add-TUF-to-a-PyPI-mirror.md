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

- Set up a PyPI mirror with [pep381client](https://pypi.python.org/pypi/pep381client).

```bash
$ cd /tmp
$ mkdir pypi-mirror
$ cd pypi-mirror
$ pip install pep381client
$ pep381run .
```

- At some point, `/tmp/pypi-mirror/web/` should contain what you need to serve your own PyPI mirror over the web.

## Install TUF

```bash
$ cd /tmp
$ git clone https://github.com/akonst/tuf.git
$ git branch interposition
$ cd tuf
$ python setup.py install
```

## Set up TUF for PyPI

1. `mkdir /home/user/quickstart/`
2. `cd /home/user/quickstart/`
3. Use [quickstart.py](https://github.com/akonst/tuf/blob/master/quickstart.py) to set up three things:
    1. `/home/user/quickstart/client`: This is the TUF metadata which we will distribute with pip.
    2. `/home/user/quickstart/keystore`: This is where the root, release, and timestamp role keys will be kept. In a production environment, you *must* secure these keys!
    3. `/home/user/quickstart/repository`: This is what a TUF-enabled PyPI mirror would actually serve.
4. (TODO: Target delegation.)

## Check out the TUF-enabled pip client

```bash
$ cd /tmp
$ git clone https://github.com/dachshund/pip.git
$ cd pip
$ python setup.py install
$ pip install Django -v --log pip.log --no-install
```

(Note that here we overwrote the virtualenv copy of pip with our modified version of pip.)