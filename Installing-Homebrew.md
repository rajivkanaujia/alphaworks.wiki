# Background #
I was really apprehensive regarding using Homebrew to manages installations on Mac. Eventually, as I used it more and more, I found out that Homebrew is a better way to manage various installations on Mac and I can reinstall (various) software and configure them on Mac multiple times with ease. 

# Install Homebrew on Mac #

```
    $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install )"
```

Running the above command for the first time will result in creating various directories. 
```
==> This script will install:
/usr/local/bin/brew
/usr/local/share/doc/homebrew
/usr/local/share/man/man1/brew.1
/usr/local/share/zsh/site-functions/_brew
/usr/local/etc/bash_completion.d/brew
/usr/local/Homebrew
==> The following existing directories will be made group writable:
/usr/local/bin
/usr/local/share
/usr/local/share/man
/usr/local/share/man/man1
==> The following existing directories will have their owner set to <user>:
/usr/local/bin
/usr/local/share
/usr/local/share/man
/usr/local/share/man/man1
==> The following existing directories will have their group set to admin:
/usr/local/bin
/usr/local/share
/usr/local/share/man
/usr/local/share/man/man1
==> The following new directories will be created:
/usr/local/etc
/usr/local/include
/usr/local/lib
/usr/local/sbin
/usr/local/var
/usr/local/opt
/usr/local/share/zsh
/usr/local/share/zsh/site-functions
/usr/local/var/homebrew
/usr/local/var/homebrew/linked
/usr/local/Cellar
/usr/local/Caskroom
/usr/local/Homebrew
/usr/local/Frameworks
==> The Xcode Command Line Tools will be installed.

Press RETURN to continue or any other key to abort

```

# Manage Dependencies during uninstalls #
* I use rmtree that uninstalls dependencies.
* See https://github.com/beeftornado/homebrew-rmtree 
* Just type following on the Terminal and you are good to use it.

```
    $ brew tap beeftornado/rmtree
    $ brew rmtree 
```


* Some important commands for brew beside "install" are 

```
    $ brew list
    $ brew search
    $ brew cask list
    $ brew update
    $ brew upgrade
    $ brew doctor
    $ brew cleanup
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.