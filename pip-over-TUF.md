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