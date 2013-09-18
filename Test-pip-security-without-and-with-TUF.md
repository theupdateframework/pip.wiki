1. **Key revocation**: we show how easy it is to revoke compromised keys with TUF. (You may manually sign packages with PGP, and keys could implicitly expire with time, but how would you explicitly and immediately revoke compromised keys?)
  1. [pip without TUF](Key-revocation-for-pip-without-TUF)
  2. [pip with TUF](Key-revocation-for-pip-with-TUF)
2. **PyPI compromise**: how is pip affected when PyPI is compromised?
  1. [pip without TUF](PyPI-compromise-and-pip-without-TUF)
  2. [pip with TUF](PyPI-compromise-and-pip-with-TUF)
3. **Replay and freeze attacks**: we prevent pip from seeing updates.
  1. [pip without TUF](Replay-and-freeze-attacks-for-pip-without-TUF)
  2. [pip with TUF](Replay-and-freeze-attacks-for-pip-with-TUF)
4. **Arbitrary package attacks**: we show pip packages with dubious origins.
  1. [pip without TUF](Arbitrary-package-attacks-for-pip-without-TUF)
  2. [pip with TUF](Arbitrary-package-attacks-for-pip-with-TUF)
5. **Slow retrieval attacks**: we trickle updates to pip. (This might allow an attacker to remotely exploit a vulnerability before an update is downloaded to completion.)
  1. [pip without TUF](Slow-retrieval-attacks-for-pip-without-TUF)
  2. [pip with TUF](Slow-retrieval-attacks-for-pip-with-TUF)
6. **Endless data attacks**: we serve endless data to pip. (This will allow an attacker to fill up the victim's hard drive.)
  1. [pip without TUF](Endless-data-attacks-for-pip-without-TUF)
  2. [pip with TUF](Endless-data-attacks-for-pip-with-TUF)


(All of these tests will be valid until [Sep 1 2014 01:54:37 UTC](http://www.wolframalpha.com/input/?i=Sep+1+2014+01%3A54%3A37+UTC), at which point all of the TUF metadata will expire.)