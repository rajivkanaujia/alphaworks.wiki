# Background #
I was really apprehensive regarding using Homebrew to manages installations on Mac. Eventually, as I used it more and more, I found out that Homebrew is a better way to manage various installation on Mac and I can reinstall (various) software and configure them on Mac multiple times with ease. 

# Install Homebrew on Mac #

```
    $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install )"

```

# Manage Dependences during uninstalls #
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
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.