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

``

We now demonstrate how to use quickstart.py to quickly get TUF metadata.

(NOTE: For pedagogical purposes, we use a low threshold number of signatures for each role. Please do *not* follow this practice for production purposes.)

```bash
$ mkdir quickstart
$ cd quickstart
$ quickstart.py --project=/tmp/pypi.updateframework.com
No handlers could be found for logger "tuf.hash"

When would you like your certificates to expire? (mm/dd/yyyy): 04/01/2013

Enter the desired threshold for the role 'root': 1
Enter a password for 'root' (1): 
Confirm: 

Enter the desired threshold for the role 'targets': 1      
Enter a password for 'targets' (1): 
Confirm: 

Enter the desired threshold for the role 'release': 1
Enter a password for 'release' (1): 
Confirm: 

Enter the desired threshold for the role 'timestamp': 1
Enter a password for 'timestamp' (1): 
Confirm: 

Successfully created the repository.
$ find . -type f
./client/metadata/previous/targets.txt
./client/metadata/previous/timestamp.txt
./client/metadata/previous/release.txt
./client/metadata/previous/root.txt
./client/metadata/current/targets.txt
./client/metadata/current/timestamp.txt
./client/metadata/current/release.txt
./client/metadata/current/root.txt
./keystore/b320565db7d76369aa86e90950e53f0ce2a1060d5bda985763fbf85bc5e78191.key
./keystore/1d1dab8b40bd8fa0ba9d88a6c560f1e1bfaed8b5483f5739a9832d444b654064.key
./keystore/a2914e361e3a9a0ca54dfda684e3d7189a1affc026ad9e26ca14462eaa167805.key
./keystore/435b00a9bdf5370c414fe97501b78127771b887d45b23dfa5a0e9e84945e10d9.key
./repository/config.cfg
./repository/metadata/targets.txt
./repository/metadata/timestamp.txt
./repository/metadata/release.txt
./repository/metadata/root.txt
./tuf.log
$ signercli.py --listkeys ./keystore/
No handlers could be found for logger "tuf.hash"

Enter the metadata directory: ./repository/metadata
[2013-03-12 02:42:08,902] [tuf.signercli] [INFO] Listing the keyids in '/home/trishank/Repositories/quickstart/keystore'
[2013-03-12 02:42:08,902] [tuf.signercli] [INFO] b320565db7d76369aa86e90950e53f0ce2a1060d5bda985763fbf85bc5e78191 : [u'timestamp']
[2013-03-12 02:42:08,902] [tuf.signercli] [INFO] 1d1dab8b40bd8fa0ba9d88a6c560f1e1bfaed8b5483f5739a9832d444b654064 : [u'release']
[2013-03-12 02:42:08,903] [tuf.signercli] [INFO] 435b00a9bdf5370c414fe97501b78127771b887d45b23dfa5a0e9e84945e10d9 : [u'root']
[2013-03-12 02:42:08,903] [tuf.signercli] [INFO] a2914e361e3a9a0ca54dfda684e3d7189a1affc026ad9e26ca14462eaa167805 : ['targets']
```

TODO:
- signercli.py