# Install python3 via Homebrew #

## Run following command on Terminal ##


```
#!bash

    $ brew install python3
    Updating Homebrew...
    ==> Auto-updated Homebrew!
    Updated 2 taps (caskroom/cask, homebrew/core).
    ==> Updated Formulae
    elasticsearch                                      kibana                                             logstash

    ==> Installing dependencies for python3: sqlite, xz
    ==> Installing python3 dependency: sqlite
    ==> Downloading https://homebrew.bintray.com/bottles/sqlite-3.18.0.sierra.bottle.tar.gz
    Already downloaded: /Users/rajiv/Library/Caches/Homebrew/sqlite-3.18.0.sierra.bottle.tar.gz
    ==> Pouring sqlite-3.18.0.sierra.bottle.tar.gz
    ==> Caveats
    This formula is keg-only, which means it was not symlinked into /usr/local.

    macOS provides an older sqlite3.

    If you need to have this software first in your PATH run:
      echo 'export PATH="/usr/local/opt/sqlite/bin:$PATH"' >> ~/.bash_profile

    For compilers to find this software you may need to set:
        LDFLAGS:  -L/usr/local/opt/sqlite/lib
        CPPFLAGS: -I/usr/local/opt/sqlite/include

    ==> Summary
    🍺  /usr/local/Cellar/sqlite/3.18.0: 11 files, 3.0MB
    ==> Installing python3 dependency: xz
    ==> Downloading https://homebrew.bintray.com/bottles/xz-5.2.3.sierra.bottle.tar.gz
    ######################################################################## 100.0%
    ==> Pouring xz-5.2.3.sierra.bottle.tar.gz
    🍺  /usr/local/Cellar/xz/5.2.3: 92 files, 1.4MB
    ==> Installing python3 
    ==> Downloading https://homebrew.bintray.com/bottles/python3-3.	6.1.sierra.bottle.1.tar.gz
    ######################################################################## 100.0%
    ==> Pouring python3-3.6.1.sierra.bottle.1.tar.gz
    ==> Using the sandbox
    ==> /usr/local/Cellar/python3/3.6.1/bin/python3 -s setup.py --no-user-cfg install --force --verbose --install-scripts=/usr/local/Cellar/python3/3.6.1/b
    ==> /usr/local/Cellar/python3/3.6.1/bin/python3 -s setup.py --no-user-cfg install --force --verbose --install-scripts=/usr/local/Cellar/python3/3.6.1/b
    ==> /usr/local/Cellar/python3/3.6.1/bin/python3 -s setup.py --no-user-cfg install --force --verbose --install-scripts=/usr/local/Cellar/python3/3.6.1/b
    ==> Caveats
    Pip, setuptools, and wheel have been installed. To update them
      pip3 install --upgrade pip setuptools wheel

    You can install Python packages with
      pip3 install <package>

    They will install into the site-package directory
      /usr/local/lib/python3.6/site-packages

    See: http://docs.brew.sh/Homebrew-and-Python.html
    ==> Summary
    🍺  /usr/local/Cellar/python3/3.6.1: 3,600 files, 55.8MB
```

# Install pip3 via Homebrew #


```
#!bash

    $ pip install --upgrade setuptools
    -bash: pip: command not found
    13:51 $ pip3 install --upgrade setuptools
    Collecting setuptools
      Using cached setuptools-35.0.1-py2.py3-none-any.whl
    Collecting packaging>=16.8 (from setuptools)
      Using cached packaging-16.8-py2.py3-none-any.whl
    Collecting appdirs>=1.4.0 (from setuptools)
      Using cached appdirs-1.4.3-py2.py3-none-any.whl
    Collecting six>=1.6.0 (from setuptools)
      Using cached six-1.10.0-py2.py3-none-any.whl
    Collecting pyparsing (from packaging>=16.8->setuptools)
      Using cached pyparsing-2.2.0-py2.py3-none-any.whl
    Installing collected packages: six, pyparsing, packaging, appdirs, setuptools
      Found existing installation: setuptools 32.2.0
        Uninstalling setuptools-32.2.0:
          Successfully uninstalled setuptools-32.2.0
    Successfully installed appdirs-1.4.3 packaging-16.8 pyparsing-2.2.0 setuptools-35.0.1 six-1.10.0
```

 
# Make changes to path #


```
#!bash

    export PATH=/usr/local/bin:$PATH
    export PATH=/usr/local/opt/sqlite/bin:$PATH
```

## Source the .bash_profile ##


```
#!bash

    $ source ~/.bash_profile
```

## Check the version of python3 and pip3 ##

```
#!bash

    $ python3 --version
    Python 3.6.1

    $ pip3 --version
    pip 9.0.1 from /usr/local/lib/python3.6/site-packages (python 3.6)
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.