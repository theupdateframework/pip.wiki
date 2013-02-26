## Set up PyPI mirror

1. Read [PEP 381](http://www.python.org/dev/peps/pep-0381/).
2. Set up a PyPI mirror with [pep381client](https://pypi.python.org/pypi/pep381client).
 1. `mkdir /home/tuf/pypi-mirror/`
 2. `cd /home/tuf/pypi-mirror/`
 3. `pip install pep381client`
 4. `pep381run .`
 5. At some point, `/home/tuf/pypi-mirror/web/` should contain what you need to serve your own PyPI mirror over the web.

## Check out the TUF-enabled pip client

1. `cd /home/tuf/`
2. `git clone https://github.com/dachshund/pip.git`
3. (TODO: set up pip with virtualenv.)

## Install TUF

1. `cd /home/tuf/`
2. `git clone https://github.com/akonst/tuf.git`
3. `cd tuf`
4. `python setup.py install`

## Set up TUF for PyPI

1. `mkdir /home/tuf/quickstart/`
2. `cd /home/tuf/quickstart/`
3. Use [quickstart.py](https://github.com/akonst/tuf/blob/master/quickstart.py) to set up three things:
    1. `/home/tuf/quickstart/client`: This is the TUF metadata which we will distribute with pip.
    2. `/home/tuf/quickstart/keystore`: This is where the root, release, and timestamp role keys will be kept. In a production environment, you *must* secure these keys!
    3. `/home/tuf/quickstart/repository`: This is what a TUF-enabled PyPI mirror would actually serve.
4. (TODO: Target delegation.)