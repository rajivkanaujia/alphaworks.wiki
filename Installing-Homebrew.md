> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.

# Background #
I was really apprehensive regarding using Homebrew to manages installations on Mac. Eventually, as I used it more and more, I found out that Homebrew is a better way to manage various installations on Mac and I can reinstall (various) software and configure them on Mac multiple times with ease.

# Install Homebrew on Mac #

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Running the above command for the first time will result in creating various directories. If you have not accepted the Xcode lic, the message at this step will ask you to do so. `sudo xcodebuild -license`


**Example installation output (Apple Silicon):**

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
==> Checking for `sudo` access (which may request your password)...
Password:
==> This script will install:
/opt/homebrew/bin/brew
/opt/homebrew/share/doc/homebrew
.
.
.
==> Pouring portable-ruby-4.0.6.arm64_big_sur.bottle.tar.gz
==> Installation successful!

==> Homebrew has enabled anonymous aggregate formulae and cask analytics.
Read the analytics documentation (and how to opt-out) here:
  https://docs.brew.sh/Analytics
No analytics data has been sent yet (nor will any be during this install run).

==> Homebrew is run entirely by unpaid volunteers. Please consider donating:
  https://github.com/Homebrew/brew#donations

==> Next steps:
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /Users/rajiv/.zprofile
    echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/rajiv/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv zsh)"
- Run brew help to get started
- Further documentation:
    https://docs.brew.sh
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