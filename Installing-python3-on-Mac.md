> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.


# Intel-based Mac - Install python3 via Homebrew #

Use this to install Python 3 if your Mac does not come with it. Run following command and check the output

```
    $ python3 --version
      Python 3.7.3
```

If you don't have it installed, continue to install it.

## Run following command on Terminal ##
This will take a while to run

```
    $ brew install python3
    Updating Homebrew...
    ==> Auto-updated Homebrew!
    Updated 1 tap (homebrew/cask).
    .
    .
    .
    ==> python
    Python has been installed as
    /usr/local/bin/python3

    Unversioned symlinks `python`, `python-config`, `pip` etc. pointing to
    `python3`, `python3-config`, `pip3` etc., respectively, have been installed into
    /usr/local/opt/python/libexec/bin

    You can install Python packages with
    pip3 install <package>
    They will install into the site-package directory
    /usr/local/lib/python3.7/site-packages

    See: https://docs.brew.sh/Homebrew-and-Python
```

# Intel-based Mac - Install pip3 via Homebrew #

```
    $ pip install --upgrade setuptools
    -bash: pip: command not found
```

```
    $ pip3 install --upgrade setuptools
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


#  Intel-based Mac - Make changes to path #

```
    export PATH=/usr/local/bin:$PATH
    export PATH=/usr/local/opt/sqlite/bin:$PATH
```

## Source the .bash_profile ##

```
    $ source ~/.bash_profile
```

## Check the version of python3 and pip3 ##

```
    $ python3 --version
    Python 3.6.1

    $ pip3 --version
    pip 9.0.1 from /usr/local/lib/python3.6/site-packages (python 3.6)
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.