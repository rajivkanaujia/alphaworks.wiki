> **Last content update:** 2026-07-27 (before this header was added; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Changing-Mac-zsh-to-bash/_history)).
>
> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.


# Background #
Mac's default shell in Catalina onwards is set to zsh. Irrespective of the reasons, I want to change my default shell to bash. There are command line options to do so too.

# How to change to bash? #
Find out list of available shells

```
$ cat /etc/shells
# List of acceptable shells for chpass(1).
# Ftpd will not allow users to connect who are not using
# one of these shells.

/bin/bash
/bin/csh
/bin/dash
/bin/ksh
/bin/sh
/bin/tcsh
/bin/zsh
```
## How to change to bash via command line ##

```
$ chsh -s /bin/bash

$ bash --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin19)
Copyright (C) 2007 Free Software Foundation, Inc.
```

Although you can use brew to upgrade to latest version of bash, I plan to stick to the one that came with Mac.

- `$brew install bash`  --> Install bash
- `$which -a bash`  --> You may have to change path to fix the newly installed bash instead of default Apple shipped bash
- `$ls -l /usr/local/bin/bash` --> location of the installation
- `$cat /etc/shells` --> Find out if the new location is in the shells
- `$sudo -i` --> get sudo access
- `$echo /usr/local/bin/bash >> /etc/shells` --> update the shells
- `$chsh -s /usr/local/bin/bash` --> change to the one installed by brew

Apple Silicon (M1/M2/M3/M4 Mac): The path is usually /opt/homebrew/bin/bash
- `$which -a bash` --> Installed and available bash
- `$echo '/opt/homebrew/bin/bash' | sudo tee -a /etc/shells` --> shell
- `$chsh -s /opt/homebrew/bin/bash` --> Change to use bash
- `$nano ~/.bash_profile` --> Create if you don't have a bash profile
- `$export PATH="/opt/homebrew/bin:$PATH"` --> Change path
- `$echo $BASH_VERSION` --> Check version


## How to change to bash via UI (Global Setting) ##
- Go to System Preferences --> Users & Groups
- Hold down the control (ctrl) key and click the User Name to open Advanced Options, and click it.
- Select the right "bash"

    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/bash_user_01.png" width=70% height=70%>

    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/bash_user_02.png" width=70% height=70%>

     <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/bash_user_03.png" width=70% height=70%>

## How to change to bash via UI for Terminal App only ##
- Open Terminal App
- Change the properties and use bash
     <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/bash_terminal_01.png" width=70% height=70%>

     <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/bash_terminal_02.png" width=70% height=70%>

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.