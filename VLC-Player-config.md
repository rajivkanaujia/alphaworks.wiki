> **Last content update:** 2020-12-19 (before this header was added; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/VLC-Player-config/_history)).
>
> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.

# Background #
In my clean Mac reinstall etc., I lose two key VLC  preferences. I like Videos to be playing in separate window so that I can see my videos playlist. I also want the video windows not to resize automatically

# Setting for Video Player #
## Disable Video Interface Resizing ##

 <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/vlc_01.png" width=70% height=70%>

## Disable Embedded Video ##

 <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/vlc_02.png" width=70% height=70%>

## Enable Audio Visualization ##

 <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/vlc_03.png" width=70% height=70%>

## Show the right buttons ##

 <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/vlc_04.png" width=30% height=30%>

<br>


# Adding TuneIn Radio

I need a radio player. This is TL/DR for Mac. The approach is documented in details at https://addons.videolan.org/p/1153982/ 
First, start a terminal window (or iTerm).

## TLDR Commands
```
$ cd Downloads/
$ curl -L https://github.com/diegofn/TuneIn-Radio-VLC/archive/master.zip > TuneinRadioVLC.zip
$ unzip TuneinRadioVLC.zip
$ sudo cp TuneIn-Radio-VLC-master/tunein.lua /Applications/VLC.app/Contents/MacOS/share/lua/sd/
$ sudo cp -R TuneIn-Radio-VLC-master/playlist/* /Applications/VLC.app/Contents/MacOS/share/lua/playlist/
```

## Details of what happens on the terminal

```
$ cd Downloads/

$ curl -L https://github.com/diegofn/TuneIn-Radio-VLC/archive/master.zip > TuneinRadioVLC.zip
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   129  100   129    0     0    586      0 --:--:-- --:--:-- --:--:--   586
100  210k    0  210k    0     0   342k      0 --:--:-- --:--:-- --:--:-- 1217k
15:54 $ unzip TuneinRadioVLC.zip
Archive:  TuneinRadioVLC.zip
c3cd86f33b5116511f30341e6a9334063fd2505e
replace TuneIn-Radio-VLC-master/.gitignore? [y]es, [n]o, [A]ll, [N]one, [r]ename: y
 extracting: TuneIn-Radio-VLC-master/.gitignore
replace TuneIn-Radio-VLC-master/README.md? [y]es, [n]o, [A]ll, [N]one, [r]ename: a
error:  invalid response [a]
replace TuneIn-Radio-VLC-master/README.md? [y]es, [n]o, [A]ll, [N]one, [r]ename: A
  inflating: TuneIn-Radio-VLC-master/README.md
  inflating: TuneIn-Radio-VLC-master/playlist/radiotime.lua
  inflating: TuneIn-Radio-VLC-master/playlist/streamtheworld.lua
  inflating: TuneIn-Radio-VLC-master/preview1.png
 extracting: TuneIn-Radio-VLC-master/resources/c57922.png
 extracting: TuneIn-Radio-VLC-master/resources/lang.png
 extracting: TuneIn-Radio-VLC-master/resources/local.png
 extracting: TuneIn-Radio-VLC-master/resources/music.png
 extracting: TuneIn-Radio-VLC-master/resources/podcast.png
 extracting: TuneIn-Radio-VLC-master/resources/presets.png
 extracting: TuneIn-Radio-VLC-master/resources/r0.png
 extracting: TuneIn-Radio-VLC-master/resources/sports.png
 extracting: TuneIn-Radio-VLC-master/resources/talk.png
  inflating: TuneIn-Radio-VLC-master/resources/trending.png
  inflating: TuneIn-Radio-VLC-master/tunein.lua
  inflating: TuneIn-Radio-VLC-master/v2/.DS_Store
  inflating: TuneIn-Radio-VLC-master/v2/extensions/tunein.lua
  inflating: TuneIn-Radio-VLC-master/v2/tunein-v2.lua

$ unzip TuneinRadioVLC.zip
Archive:  TuneinRadioVLC.zip
c3cd86f33b5116511f30341e6a9334063fd2505e
replace TuneIn-Radio-VLC-master/.gitignore? [y]es, [n]o, [A]ll, [N]one, [r]ename: A
 extracting: TuneIn-Radio-VLC-master/.gitignore
  inflating: TuneIn-Radio-VLC-master/README.md
  inflating: TuneIn-Radio-VLC-master/playlist/radiotime.lua
  inflating: TuneIn-Radio-VLC-master/playlist/streamtheworld.lua
  inflating: TuneIn-Radio-VLC-master/preview1.png
 extracting: TuneIn-Radio-VLC-master/resources/c57922.png
 extracting: TuneIn-Radio-VLC-master/resources/lang.png
 extracting: TuneIn-Radio-VLC-master/resources/local.png
 extracting: TuneIn-Radio-VLC-master/resources/music.png
 extracting: TuneIn-Radio-VLC-master/resources/podcast.png
 extracting: TuneIn-Radio-VLC-master/resources/presets.png
 extracting: TuneIn-Radio-VLC-master/resources/r0.png
 extracting: TuneIn-Radio-VLC-master/resources/sports.png
 extracting: TuneIn-Radio-VLC-master/resources/talk.png
  inflating: TuneIn-Radio-VLC-master/resources/trending.png
  inflating: TuneIn-Radio-VLC-master/tunein.lua
  inflating: TuneIn-Radio-VLC-master/v2/.DS_Store
  inflating: TuneIn-Radio-VLC-master/v2/extensions/tunein.lua
  inflating: TuneIn-Radio-VLC-master/v2/tunein-v2.lua

$ sudo cp TuneIn-Radio-VLC-master/tunein.lua /Applications/VLC.app/Contents/MacOS/share/lua/sd/
Password:

$ sudo cp -R TuneIn-Radio-VLC-master/playlist/* /Applications/VLC.app/Contents/MacOS/share/lua/playlist/
```

## Check the TuneIn contents
 <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/vlc_05.png" width=70% height=70%>


---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.

