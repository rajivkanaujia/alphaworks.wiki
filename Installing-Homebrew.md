# Background #
I was really apprehensive regarding using Homebrew to manages installations on Mac. Eventually, as I used it more and more, I found out that Homebrew is a better way to manage various installations on Mac and I can reinstall (various) software and configure them on Mac multiple times with ease.

# Install Homebrew on Mac #

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

<<<<<<< HEAD
Running the above command for the first time will result in creating various directories. If you have not accepted the Xcode lic, the message at this step will ask you to do so. `sudo xcodebuild -license`


```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
=======
Password:
==> This script will install:
/usr/local/bin/brew
/usr/local/share/doc/homebrew
/usr/local/share/man/man1/brew.1
/usr/local/share/zsh/site-functions/_brew
/usr/local/etc/bash_completion.d/brew
/usr/local/Homebrew
<<<<<<< HEAD
==> The following new directories will be created:
/usr/local/bin
=======
/usr/local/etc
/usr/local/include
/usr/local/lib
/usr/local/sbin
<<<<<<< HEAD
/usr/local/share
=======
>>>>>>> wiki_001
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
<<<<<<< HEAD

Press RETURN to continue or any other key to abort
==> /usr/bin/sudo /bin/mkdir -p /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks
==> /usr/bin/sudo /bin/chmod g+rwx /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks
==> /usr/bin/sudo /usr/sbin/chown rajiv /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks
==> /usr/bin/sudo /usr/bin/chgrp admin /usr/local/bin /usr/local/etc /usr/local/include /usr/local/lib /usr/local/sbin /usr/local/share /usr/local/var /usr/local/opt /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew /usr/local/var/homebrew/linked /usr/local/Cellar /usr/local/Caskroom /usr/local/Homebrew /usr/local/Frameworks
==> /usr/bin/sudo /bin/mkdir -p /Users/rajiv/Library/Caches/Homebrew
==> /usr/bin/sudo /bin/chmod g+rwx /Users/rajiv/Library/Caches/Homebrew
==> /usr/bin/sudo /usr/sbin/chown rajiv /Users/rajiv/Library/Caches/Homebrew
You have not agreed to the Xcode license.
Before running the installer again please agree to the license by opening
Xcode.app or running:
    sudo xcodebuild -license
```

Once you have accepted the license of Xcode, the home-brew installation will work
```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
==> This script will install:
/usr/local/bin/brew
/usr/local/share/doc/homebrew
/usr/local/share/man/man1/brew.1
/usr/local/share/zsh/site-functions/_brew
/usr/local/etc/bash_completion.d/brew
/usr/local/Homebrew
==> The following existing directories will be made writable by user only:
/usr/local/share/zsh
/usr/local/share/zsh/site-functions

Press RETURN to continue or any other key to abort
==> /usr/bin/sudo /bin/chmod u+rwx /usr/local/share/zsh /usr/local/share/zsh/site-functions
==> /usr/bin/sudo /bin/chmod 755 /usr/local/share/zsh /usr/local/share/zsh/site-functions
==> Downloading and installing Homebrew...
remote: Enumerating objects: 102, done.
remote: Counting objects: 100% (102/102), done.
remote: Compressing objects: 100% (84/84), done.
remote: Total 159987 (delta 29), reused 77 (delta 17), pack-reused 159885
Receiving objects: 100% (159987/159987), 40.98 MiB | 28.24 MiB/s, done.
Resolving deltas: 100% (118526/118526), done.
From https://github.com/Homebrew/brew
 * [new branch]      master              -> origin/master
 * [new branch]      sorbet-files-update -> origin/sorbet-files-update
 * [new tag]             0.1                 -> 0.1
 * [new tag]             0.2                 -> 0.2
 * [new tag]             0.3                 -> 0.3
 * [new tag]             0.4                 -> 0.4
 * [new tag]             0.5                 -> 0.5
 * [new tag]             0.6                 -> 0.6
 * [new tag]             0.7                 -> 0.7
 * [new tag]             0.7.1               -> 0.7.1
 * [new tag]             0.8                 -> 0.8
 * [new tag]             0.8.1               -> 0.8.1
 * [new tag]             0.9                 -> 0.9
 * [new tag]             0.9.1               -> 0.9.1
 * [new tag]             0.9.2               -> 0.9.2
 * [new tag]             0.9.3               -> 0.9.3
 * [new tag]             0.9.4               -> 0.9.4
 * [new tag]             0.9.5               -> 0.9.5
 * [new tag]             0.9.8               -> 0.9.8
 * [new tag]             0.9.9               -> 0.9.9
 * [new tag]             1.0.0               -> 1.0.0
 * [new tag]             1.0.1               -> 1.0.1
 * [new tag]             1.0.2               -> 1.0.2
 * [new tag]             1.0.3               -> 1.0.3
 * [new tag]             1.0.4               -> 1.0.4
 * [new tag]             1.0.5               -> 1.0.5
 * [new tag]             1.0.6               -> 1.0.6
 * [new tag]             1.0.7               -> 1.0.7
 * [new tag]             1.0.8               -> 1.0.8
 * [new tag]             1.0.9               -> 1.0.9
 * [new tag]             1.1.0               -> 1.1.0
 * [new tag]             1.1.1               -> 1.1.1
 * [new tag]             1.1.10              -> 1.1.10
 * [new tag]             1.1.11              -> 1.1.11
 * [new tag]             1.1.12              -> 1.1.12
 * [new tag]             1.1.13              -> 1.1.13
 * [new tag]             1.1.2               -> 1.1.2
 * [new tag]             1.1.3               -> 1.1.3
 * [new tag]             1.1.4               -> 1.1.4
 * [new tag]             1.1.5               -> 1.1.5
 * [new tag]             1.1.6               -> 1.1.6
 * [new tag]             1.1.7               -> 1.1.7
 * [new tag]             1.1.8               -> 1.1.8
 * [new tag]             1.1.9               -> 1.1.9
 * [new tag]             1.2.0               -> 1.2.0
 * [new tag]             1.2.1               -> 1.2.1
 * [new tag]             1.2.2               -> 1.2.2
 * [new tag]             1.2.3               -> 1.2.3
 * [new tag]             1.2.4               -> 1.2.4
 * [new tag]             1.2.5               -> 1.2.5
 * [new tag]             1.2.6               -> 1.2.6
 * [new tag]             1.3.0               -> 1.3.0
 * [new tag]             1.3.1               -> 1.3.1
 * [new tag]             1.3.2               -> 1.3.2
 * [new tag]             1.3.3               -> 1.3.3
 * [new tag]             1.3.4               -> 1.3.4
 * [new tag]             1.3.5               -> 1.3.5
 * [new tag]             1.3.6               -> 1.3.6
 * [new tag]             1.3.7               -> 1.3.7
 * [new tag]             1.3.8               -> 1.3.8
 * [new tag]             1.3.9               -> 1.3.9
 * [new tag]             1.4.0               -> 1.4.0
 * [new tag]             1.4.1               -> 1.4.1
 * [new tag]             1.4.2               -> 1.4.2
 * [new tag]             1.4.3               -> 1.4.3
 * [new tag]             1.5.0               -> 1.5.0
 * [new tag]             1.5.1               -> 1.5.1
 * [new tag]             1.5.10              -> 1.5.10
 * [new tag]             1.5.11              -> 1.5.11
 * [new tag]             1.5.12              -> 1.5.12
 * [new tag]             1.5.13              -> 1.5.13
 * [new tag]             1.5.14              -> 1.5.14
 * [new tag]             1.5.2               -> 1.5.2
 * [new tag]             1.5.3               -> 1.5.3
 * [new tag]             1.5.4               -> 1.5.4
 * [new tag]             1.5.5               -> 1.5.5
 * [new tag]             1.5.6               -> 1.5.6
 * [new tag]             1.5.7               -> 1.5.7
 * [new tag]             1.5.8               -> 1.5.8
 * [new tag]             1.5.9               -> 1.5.9
 * [new tag]             1.6.0               -> 1.6.0
 * [new tag]             1.6.1               -> 1.6.1
 * [new tag]             1.6.10              -> 1.6.10
 * [new tag]             1.6.11              -> 1.6.11
 * [new tag]             1.6.12              -> 1.6.12
 * [new tag]             1.6.13              -> 1.6.13
 * [new tag]             1.6.14              -> 1.6.14
 * [new tag]             1.6.15              -> 1.6.15
 * [new tag]             1.6.16              -> 1.6.16
 * [new tag]             1.6.17              -> 1.6.17
 * [new tag]             1.6.2               -> 1.6.2
 * [new tag]             1.6.3               -> 1.6.3
 * [new tag]             1.6.4               -> 1.6.4
 * [new tag]             1.6.5               -> 1.6.5
 * [new tag]             1.6.6               -> 1.6.6
 * [new tag]             1.6.7               -> 1.6.7
 * [new tag]             1.6.8               -> 1.6.8
 * [new tag]             1.6.9               -> 1.6.9
 * [new tag]             1.7.0               -> 1.7.0
 * [new tag]             1.7.1               -> 1.7.1
 * [new tag]             1.7.2               -> 1.7.2
 * [new tag]             1.7.3               -> 1.7.3
 * [new tag]             1.7.4               -> 1.7.4
 * [new tag]             1.7.5               -> 1.7.5
 * [new tag]             1.7.6               -> 1.7.6
 * [new tag]             1.7.7               -> 1.7.7
 * [new tag]             1.8.0               -> 1.8.0
 * [new tag]             1.8.1               -> 1.8.1
 * [new tag]             1.8.2               -> 1.8.2
 * [new tag]             1.8.3               -> 1.8.3
 * [new tag]             1.8.4               -> 1.8.4
 * [new tag]             1.8.5               -> 1.8.5
 * [new tag]             1.8.6               -> 1.8.6
 * [new tag]             1.9.0               -> 1.9.0
 * [new tag]             1.9.1               -> 1.9.1
 * [new tag]             1.9.2               -> 1.9.2
 * [new tag]             1.9.3               -> 1.9.3
 * [new tag]             2.0.0               -> 2.0.0
 * [new tag]             2.0.1               -> 2.0.1
 * [new tag]             2.0.2               -> 2.0.2
 * [new tag]             2.0.3               -> 2.0.3
 * [new tag]             2.0.4               -> 2.0.4
 * [new tag]             2.0.5               -> 2.0.5
 * [new tag]             2.0.6               -> 2.0.6
 * [new tag]             2.1.0               -> 2.1.0
 * [new tag]             2.1.1               -> 2.1.1
 * [new tag]             2.1.10              -> 2.1.10
 * [new tag]             2.1.11              -> 2.1.11
 * [new tag]             2.1.12              -> 2.1.12
 * [new tag]             2.1.13              -> 2.1.13
 * [new tag]             2.1.14              -> 2.1.14
 * [new tag]             2.1.15              -> 2.1.15
 * [new tag]             2.1.16              -> 2.1.16
 * [new tag]             2.1.2               -> 2.1.2
 * [new tag]             2.1.3               -> 2.1.3
 * [new tag]             2.1.4               -> 2.1.4
 * [new tag]             2.1.5               -> 2.1.5
 * [new tag]             2.1.6               -> 2.1.6
 * [new tag]             2.1.7               -> 2.1.7
 * [new tag]             2.1.8               -> 2.1.8
 * [new tag]             2.1.9               -> 2.1.9
 * [new tag]             2.2.0               -> 2.2.0
 * [new tag]             2.2.1               -> 2.2.1
 * [new tag]             2.2.10              -> 2.2.10
 * [new tag]             2.2.11              -> 2.2.11
 * [new tag]             2.2.12              -> 2.2.12
 * [new tag]             2.2.13              -> 2.2.13
 * [new tag]             2.2.14              -> 2.2.14
 * [new tag]             2.2.15              -> 2.2.15
 * [new tag]             2.2.16              -> 2.2.16
 * [new tag]             2.2.17              -> 2.2.17
 * [new tag]             2.2.2               -> 2.2.2
 * [new tag]             2.2.3               -> 2.2.3
 * [new tag]             2.2.4               -> 2.2.4
 * [new tag]             2.2.5               -> 2.2.5
 * [new tag]             2.2.6               -> 2.2.6
 * [new tag]             2.2.7               -> 2.2.7
 * [new tag]             2.2.8               -> 2.2.8
 * [new tag]             2.2.9               -> 2.2.9
 * [new tag]             2.3.0               -> 2.3.0
 * [new tag]             2.4.0               -> 2.4.0
 * [new tag]             2.4.1               -> 2.4.1
 * [new tag]             2.4.10              -> 2.4.10
 * [new tag]             2.4.11              -> 2.4.11
 * [new tag]             2.4.12              -> 2.4.12
 * [new tag]             2.4.13              -> 2.4.13
 * [new tag]             2.4.14              -> 2.4.14
 * [new tag]             2.4.15              -> 2.4.15
 * [new tag]             2.4.16              -> 2.4.16
 * [new tag]             2.4.2               -> 2.4.2
 * [new tag]             2.4.3               -> 2.4.3
 * [new tag]             2.4.4               -> 2.4.4
 * [new tag]             2.4.5               -> 2.4.5
 * [new tag]             2.4.6               -> 2.4.6
 * [new tag]             2.4.7               -> 2.4.7
 * [new tag]             2.4.8               -> 2.4.8
 * [new tag]             2.4.9               -> 2.4.9
 * [new tag]             2.5.0               -> 2.5.0
 * [new tag]             2.5.1               -> 2.5.1
 * [new tag]             2.5.10              -> 2.5.10
 * [new tag]             2.5.11              -> 2.5.11
 * [new tag]             2.5.2               -> 2.5.2
 * [new tag]             2.5.3               -> 2.5.3
 * [new tag]             2.5.4               -> 2.5.4
 * [new tag]             2.5.5               -> 2.5.5
 * [new tag]             2.5.6               -> 2.5.6
 * [new tag]             2.5.7               -> 2.5.7
 * [new tag]             2.5.8               -> 2.5.8
 * [new tag]             2.5.9               -> 2.5.9
HEAD is now at 125555752 Merge pull request #9192 from reitermarkus/fix-audit
==> Homebrew is run entirely by unpaid volunteers. Please consider donating:
  https://github.com/Homebrew/brew#donations
==> Tapping homebrew/core
Cloning into '/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core'...
remote: Enumerating objects: 69, done.
remote: Counting objects: 100% (69/69), done.
remote: Compressing objects: 100% (46/46), done.
remote: Total 837893 (delta 41), reused 40 (delta 23), pack-reused 837824
Receiving objects: 100% (837893/837893), 327.70 MiB | 27.75 MiB/s, done.
Resolving deltas: 100% (564860/564860), done.
Tapped 2 commands and 5351 formulae (5,636 files, 360.2MB).
Already up-to-date.
==> Installation successful!

==> Homebrew has enabled anonymous aggregate formulae and cask analytics.
Read the analytics documentation (and how to opt-out) here:
  https://docs.brew.sh/Analytics
No analytics data has been sent yet (or will be during this `install` run).

==> Homebrew is run entirely by unpaid volunteers. Please consider donating:
  https://github.com/Homebrew/brew#donations

==> Next steps:
- Run `brew help` to get started
- Further documentation:
    https://docs.brew.sh
```


=======
==> The Xcode Command Line Tools will be installed.

Press RETURN to continue or any other key to abort
```
>>>>>>> wiki_001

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