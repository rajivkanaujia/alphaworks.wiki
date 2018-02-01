```
Note: You will have to use "Terminal" program for executing some of the commands
```

---

# Bluetooth
## Remove auto-connecting to a blue tooth audio device

```
$ sudo defaults write /Library/Preferences/com.apple.Bluetooth.plist DontPageAudioDevices 1
``` 

---
 
# Finder #
## See the hidden files ##

```
$ killall Finder
$ defaults write com.apple.Finder AppleShowAllFiles YES
$ killall Finder
``` 
 
## Hide hidden files ##

```
$ killall Finder
$ defaults write com.apple.Finder AppleShowAllFiles NO
$ killall Finder
``` 

---
  
# How To Change All Email Attachments To View As Icon #
* Open Terminal
* Run the following: 

```
$ defaults write com.apple.mail DisableInlineAttachmentViewing -bool yes
```

* Press Return.
* Quit Mail then Relaunch it.

---

# Open File in an editor #
## Opening file in TextEdit ##

```
$ open -a TextEdit filename
```

-t opens in the default editor (i.e. if you use BBEdit, TextMate, etc.)
-e will open the file specifically in TextEdit

## Example: Open in an app called Brackets ##

```
$ open -a Brackets filename
```
---

# Remove duplicates in bash_history #

```
$ nl ~/.bash_history | sort -k 2  -k 1,1nr| uniq -f 1 | sort -n | cut -f 2 > unduped_history
$ cp unduped_history ~/.bash_history
```
---

Note: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.