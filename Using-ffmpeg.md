> **Last content update:** 2020-12-19 (before this header was added; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Using-ffmpeg/_history)).
>
> **Mac platform:** Unless otherwise noted, the Mac instructions were originally performed on Intel-based Macs.



## Commands ##

v.mp4 is the video file that I want to overlay with a.mp4 audio track

```
$ ffmpeg -i v.mp4 -i a.mp4 -acodec copy -vcodec copy -map 0:v:0 -map 1:a:0 combined_file.mov
$ ffmpeg -i v.webm -i a.webm -acodec copy -vcodec copy -map 0:v:0 -map 1:a:0 combined_file.webm
```


## Install ##
```
$ brew reinstall ffmpeg
==> Downloading https://homebrew.bintray.com/bottles/aom-2.0.0.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/c4a83e9bc36bc1fe6633d8a4fef10436e5c79e825352e6562d776dcff6dbcd08?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/dav1d-0.7.1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/72583c13b3f1a20ebf5bb51a44d23e29cbb19de60ee3cd9b2530dfd5f3061283?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libpng-1.6.37.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/c8e74da602c21f978cd7ee3d489979b4fc6681e71f678a1d99012943ee3a909f?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/freetype-2.10.2.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/16500bbd77b8bbeb9a4ad432c795df313c8ac108f31a28119b794000d2ba05f2?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/fontconfig-2.13.1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/64ff208b28613dfe2a65b9d74fd9b0129f3ca7e423db78329144cdaf51b36f70?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/frei0r-1.7.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/5076041b5f3d76b94866ab2b97ad34523ee40cfa314e6f7d2bf460ce304de872?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/gmp-6.2.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/2e6acd6e62d1b8ef0800061e113aea30a63f56b32b99c010234c0420fd6d3ecf?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/bdw-gc-8.0.4.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/3c8765da91b046c3ab3f73fb00f885608dc4d8415071ca0170f4aa7b1048a6bf?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libffi-3.3.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libtool-2.4.6_2.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/af317b35d0a394b7ef55fba4950735b0392d9f31bececebf9c412261c23a01fc?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libunistring-0.9.10.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/ce746662b98d93511b86920011b5cafcd2eecbce4c9c40d8c52a143cdf708456?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/pkg-config-0.29.2_3.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/80f141e695f73bd058fd82e9f539dc67471666ff6800c5e280b5af7d3050f435?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/guile-3.0.4.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/82d5ae8de3a1c8bf11e35b53487d6dbd14536376d04b9939df052f2eac66f0f0?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/gettext-0.21.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/cdea54f52b7c36ebcb5fe26a1cf736d7cd6fd5f2fd016dd8357a8624ffd6b5f8?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libidn2-2.3.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/0908585cca518a83f101b2edc0417a26a4b4fc8b76e393c6f6672de6e595c914?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libtasn1-4.16.0.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/nettle-3.6.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/7ac7677ba653dbef81dd83ed8cde3dfcb7b464d04442886c396179932f4f9faa?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/p11-kit-0.23.21.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/ed88cc1b217c82bcef27d3ca176fb8e641845b7d9f7639005c98c400ee3ee862?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libevent-2.1.12.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/b5f5e7607d76b9b41ecac6df72ab5797079a9367055bb305514917595e63a323?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/unbound-1.11.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/7e5335d2a33ade460682fd38c9b401921dcdacf151e5d16ecb5b0ee4ef522794?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/gnutls-3.6.15.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/513407ec28ac63623dbc05ac6880d59cf7c082827687dfda7d0f065232151878?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/lame-3.100.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/02b6a2cbf9b902225308bc90c8314699761cbdcd13628271579f5345d8160af2?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/fribidi-1.0.10.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/pcre-8.44.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/f8ac266e04f984fa55091a43f0fdc39a40d57c2489d289a186c88ccedaba7eeb?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/glib-2.66.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/142399144487c3f9e93342dfa39ecf6116174ac237481cd6bacb18790f34a6a3?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/lzo-2.10.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/pixman-0.40.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/1862e6826a4bedb97af8dcb9ab849c69754226ed92e5ee19267fa33ee96f94f8?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/cairo-1.16.0_3.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/6a23a68837269a8410a54950fdc8883feda091f221118370f1bfd3adbf5ee89c?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/gobject-introspection-1.66.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/78481011ce21a280d5803f867c7760ef263306ea32f5a171a38132870b366286?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/graphite2-1.3.14.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/harfbuzz-2.7.2.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/daeed137364e3e37450e763fafb14fdd53bd4cd2bdd93b579392947f7d5b7ea3?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libass-0.14.0_1.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/31612c258eb45354a212ec42c240676b0b297f6a7ef7693b666f3986c14c3c26?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libbluray-1.2.0.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/9c6ef542e0a86886c669d99765c9a4f649e62a6e48ebd5a2dd961255e8657426?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libsoxr-0.1.3.catalina.bottle.1.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libvidstab-1.1.0.catalina.bottle.1.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libogg-1.3.4.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/b95bbf935f48878bd96d1c0e6557a017aa18cb17a080bc3ef9308b6415c278ef?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libvorbis-1.3.7.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/432eb21045d9dfac3ef879648d845d894cc828862f5498448fe98c0141ef5cd0?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libvpx-1.9.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/19a684e5b0a2109b40a6c412517ad8639200c76d8bd527e98fc24d9589bb1c4e?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/opencore-amr-0.1.5.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/424d294d95aa7539842f1c2402a0be6ba558fa22680a0f5681998b12cf45a152?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/jpeg-9d.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/8f7b82a952fb3937889c7f22da1403e5338cd320495917eb26b0c5b2e614791c?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libtiff-4.1.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/449bd9123e73e4c4eab85b77322d769cc9df0f6adab05e9b9319b012d1215a68?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/little-cms2-2.11.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/b0fe7486871b0fb0e34012f48bce09e96229e5e2985d64e7a0164c2847e41975?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/openjpeg-2.3.1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/29b9e0e1ed01683fd26a2fb07d7ee354d8d236033305d8b0ca1dd5f36568fc65?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/opus-1.3.1.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/5cb191f66da0ef2b8d03985c79cb18a59506aaba8a01cc0b1a821c293e88d576?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/rav1e-0.3.4.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/ee813b17cb949b695b9a199598b87370decbd7b9b2bfa1400aacd5542c2f73de?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/rtmpdump-2.4%2B20151223_1.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/flac-1.3.3.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/3d33119f1e513ad58f20722e41498fc23315d756a834d8b346cee6842f45fea1?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libsndfile-1.0.30.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/bf93a0083eecbcadc7eb391b9f429e0f55c4f571b5f4d9104cfaf60f8e5932dc?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/libsamplerate-0.1.9_1.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/36215e2af706686ca333a685a08121d4516d831d0ab99e4188002b7ceb5886c9?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/rubberband-1.9.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/4598d98fb8994cd6545f5858a38beae10b43968317b53ec0916542d95355f27c?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/sdl2-2.0.12_1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/4dcd635465d16372ca7a7bb2b94221aa21de02f681a22e9239d095b66fb00c63?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/snappy-1.1.8.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/speex-1.2.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/0f83411cb7338f92a588672d127c902e0b45d1f7276befa2206bc870208d5bb0?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/srt-1.4.1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/bbadac0b96337c84604feba7fc654cf1c1bb8040a616e0ee2603e580da5e5df5?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/giflib-5.2.1.catalina.bottle.tar.gz
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/webp-1.1.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/27c76a7054277ff5a2e844c5996fc731d8644acbaaa505d35dba42c4a48a0c51?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/leptonica-1.80.0.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/2772ab6d50bb48132db5bf6d2d7b4086058635c060392dc375b23769513ebca7?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/tesseract-4.1.1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/81ff467946d9c85151c86819034cd183a983b4a3fa10374c7f039a5ec3ef0d82?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/theora-1.1.1.catalina.bottle.3.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/69f9b7922ddae2c007ad5329d53067838e2208051f3a54926f8cb46a7753b1a3?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/x264-r3011.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/ba7da48fdd2dc85d18cf8ab11563bc9bfc04493a65a9909c5f70c84433ce5a7c?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/x265-3.4.catalina.bottle.1.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/a24f202256e98285ed39c80277b2aa5d9eba2b5f37ee7f05993b269b3033684e?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/xvid-1.3.7.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/ace5fea6272f3594b5c8fca6f1fe03c41c50a14af8599751571c5e44a49a5a53?response-content-disposit
######################################################################## 100.0%
==> Downloading https://homebrew.bintray.com/bottles/ffmpeg-4.3.1_1.catalina.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/c6c0e23c31d58dca7f43c6569370cad265042192a35d1cc531f58c006e250a6c?response-content-disposit
######################################################################## 100.0%
==> Reinstalling ffmpeg
==> Installing dependencies for ffmpeg: aom, dav1d, libpng, freetype, fontconfig, frei0r, gmp, bdw-gc, libffi, libtool, libunistring, pkg-config, guile, gettext, libidn2, libtasn1, nettle, p11-kit, libevent, unbound, gnutls, lame, fribidi, pcre, glib, lzo, pixman, cairo, gobject-introspection, graphite2, harfbuzz, libass, libbluray, libsoxr, libvidstab, libogg, libvorbis, libvpx, opencore-amr, jpeg, libtiff, little-cms2, openjpeg, opus, rav1e, rtmpdump, flac, libsndfile, libsamplerate, rubberband, sdl2, snappy, speex, srt, giflib, webp, leptonica, tesseract, theora, x264, x265 and xvid
==> Installing ffmpeg dependency: aom
==> Pouring aom-2.0.0.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/aom/2.0.0: 19 files, 16.1MB
==> Installing ffmpeg dependency: dav1d
==> Pouring dav1d-0.7.1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/dav1d/0.7.1: 15 files, 1.4MB
==> Installing ffmpeg dependency: libpng
==> Pouring libpng-1.6.37.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libpng/1.6.37: 27 files, 1.2MB
==> Installing ffmpeg dependency: freetype
==> Pouring freetype-2.10.2.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/freetype/2.10.2: 61 files, 2.3MB
==> Installing ffmpeg dependency: fontconfig
==> Pouring fontconfig-2.13.1.catalina.bottle.tar.gz
==> Regenerating font cache, this may take a while
==> /usr/local/Cellar/fontconfig/2.13.1/bin/fc-cache -frv
🍺  /usr/local/Cellar/fontconfig/2.13.1: 531 files, 3.4MB
==> Installing ffmpeg dependency: frei0r
==> Pouring frei0r-1.7.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/frei0r/1.7.0: 128 files, 2.3MB
==> Installing ffmpeg dependency: gmp
==> Pouring gmp-6.2.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/gmp/6.2.0: 20 files, 3.2MB
==> Installing ffmpeg dependency: bdw-gc
==> Pouring bdw-gc-8.0.4.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/bdw-gc/8.0.4: 69 files, 1.5MB
==> Installing ffmpeg dependency: libffi
==> Pouring libffi-3.3.catalina.bottle.tar.gz
==> Caveats
libffi is keg-only, which means it was not symlinked into /usr/local,
because macOS already provides this software and installing another version in
parallel can cause all kinds of trouble.

For compilers to find libffi you may need to set:
  export LDFLAGS="-L/usr/local/opt/libffi/lib"
  export CPPFLAGS="-I/usr/local/opt/libffi/include"

==> Summary
🍺  /usr/local/Cellar/libffi/3.3: 16 files, 489.4KB
==> Installing ffmpeg dependency: libtool
==> Pouring libtool-2.4.6_2.catalina.bottle.tar.gz
==> Caveats
In order to prevent conflicts with Apple's own libtool we have prepended a "g"
so, you have instead: glibtool and glibtoolize.
==> Summary
🍺  /usr/local/Cellar/libtool/2.4.6_2: 71 files, 3.7MB
==> Installing ffmpeg dependency: libunistring
==> Pouring libunistring-0.9.10.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libunistring/0.9.10: 54 files, 4.4MB
==> Installing ffmpeg dependency: pkg-config
==> Pouring pkg-config-0.29.2_3.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/pkg-config/0.29.2_3: 11 files, 623.8KB
==> Installing ffmpeg dependency: guile
==> Pouring guile-3.0.4.catalina.bottle.1.tar.gz
==> Caveats
Guile libraries can now be installed here:
    Source files: /usr/local/share/guile/site/3.0
  Compiled files: /usr/local/lib/guile/3.0/site-ccache
      Extensions: /usr/local/lib/guile/3.0/extensions

Add the following to your .bashrc or equivalent:
  export GUILE_LOAD_PATH="/usr/local/share/guile/site/3.0"
  export GUILE_LOAD_COMPILED_PATH="/usr/local/lib/guile/3.0/site-ccache"
  export GUILE_SYSTEM_EXTENSIONS_PATH="/usr/local/lib/guile/3.0/extensions"
==> Summary
🍺  /usr/local/Cellar/guile/3.0.4: 830 files, 56.5MB
==> Installing ffmpeg dependency: gettext
==> Pouring gettext-0.21.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/gettext/0.21: 1,953 files, 19.0MB
==> Installing ffmpeg dependency: libidn2
==> Pouring libidn2-2.3.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libidn2/2.3.0: 70 files, 727.8KB
==> Installing ffmpeg dependency: libtasn1
==> Pouring libtasn1-4.16.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libtasn1/4.16.0: 60 files, 404.5KB
==> Installing ffmpeg dependency: nettle
==> Pouring nettle-3.6.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/nettle/3.6: 87 files, 2.4MB
==> Installing ffmpeg dependency: p11-kit
==> Pouring p11-kit-0.23.21.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/p11-kit/0.23.21: 63 files, 3.0MB
==> Installing ffmpeg dependency: libevent
==> Pouring libevent-2.1.12.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libevent/2.1.12: 57 files, 1.9MB
==> Installing ffmpeg dependency: unbound
==> Pouring unbound-1.11.0.catalina.bottle.tar.gz
==> Caveats
To have launchd start unbound now and restart at startup:
  sudo brew services start unbound
==> Summary
🍺  /usr/local/Cellar/unbound/1.11.0: 57 files, 5.2MB
==> Installing ffmpeg dependency: gnutls
==> Pouring gnutls-3.6.15.catalina.bottle.tar.gz
==> Caveats
If you are going to use the Guile bindings you will need to add the following
to your .bashrc or equivalent in order for Guile to find the TLS certificates
database:
  export GUILE_TLS_CERTIFICATE_DIRECTORY=/usr/local/etc/gnutls/
==> Summary
🍺  /usr/local/Cellar/gnutls/3.6.15: 1,250 files, 10.8MB
==> Installing ffmpeg dependency: lame
==> Pouring lame-3.100.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/lame/3.100: 27 files, 2.2MB
==> Installing ffmpeg dependency: fribidi
==> Pouring fribidi-1.0.10.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/fribidi/1.0.10: 67 files, 609KB
==> Installing ffmpeg dependency: pcre
==> Pouring pcre-8.44.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/pcre/8.44: 204 files, 5.5MB
==> Installing ffmpeg dependency: glib
==> Pouring glib-2.66.0.catalina.bottle.tar.gz
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/glib/2.66.0: 436 files, 15MB
==> Installing ffmpeg dependency: lzo
==> Pouring lzo-2.10.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/lzo/2.10: 31 files, 546.7KB
==> Installing ffmpeg dependency: pixman
==> Pouring pixman-0.40.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/pixman/0.40.0: 14 files, 1.3MB
==> Installing ffmpeg dependency: cairo
==> Pouring cairo-1.16.0_3.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/cairo/1.16.0_3: 117 files, 5.7MB
==> Installing ffmpeg dependency: gobject-introspection
==> Pouring gobject-introspection-1.66.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/gobject-introspection/1.66.0: 191 files, 12.6MB
==> Installing ffmpeg dependency: graphite2
==> Pouring graphite2-1.3.14.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/graphite2/1.3.14: 18 files, 235.5KB
==> Installing ffmpeg dependency: harfbuzz
==> Pouring harfbuzz-2.7.2.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/harfbuzz/2.7.2: 68 files, 6.2MB
==> Installing ffmpeg dependency: libass
==> Pouring libass-0.14.0_1.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libass/0.14.0_1: 10 files, 522.2KB
==> Installing ffmpeg dependency: libbluray
==> Pouring libbluray-1.2.0.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libbluray/1.2.0: 21 files, 1.5MB
==> Installing ffmpeg dependency: libsoxr
==> Pouring libsoxr-0.1.3.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libsoxr/0.1.3: 29 files, 276KB
==> Installing ffmpeg dependency: libvidstab
==> Pouring libvidstab-1.1.0.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libvidstab/1.1.0: 25 files, 136.6KB
==> Installing ffmpeg dependency: libogg
==> Pouring libogg-1.3.4.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libogg/1.3.4: 97 files, 476.9KB
==> Installing ffmpeg dependency: libvorbis
==> Pouring libvorbis-1.3.7.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libvorbis/1.3.7: 157 files, 2.3MB
==> Installing ffmpeg dependency: libvpx
==> Pouring libvpx-1.9.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libvpx/1.9.0: 17 files, 3MB
==> Installing ffmpeg dependency: opencore-amr
==> Pouring opencore-amr-0.1.5.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/opencore-amr/0.1.5: 17 files, 645.5KB
==> Installing ffmpeg dependency: jpeg
==> Pouring jpeg-9d.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/jpeg/9d: 21 files, 775.2KB
==> Installing ffmpeg dependency: libtiff
==> Pouring libtiff-4.1.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libtiff/4.1.0: 247 files, 3.7MB
==> Installing ffmpeg dependency: little-cms2
==> Pouring little-cms2-2.11.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/little-cms2/2.11: 21 files, 1MB
==> Installing ffmpeg dependency: openjpeg
==> Pouring openjpeg-2.3.1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/openjpeg/2.3.1: 516 files, 13.9MB
==> Installing ffmpeg dependency: opus
==> Pouring opus-1.3.1.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/opus/1.3.1: 17 files, 982.3KB
==> Installing ffmpeg dependency: rav1e
==> Pouring rav1e-0.3.4.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/rav1e/0.3.4: 13 files, 66.5MB
==> Installing ffmpeg dependency: rtmpdump
==> Pouring rtmpdump-2.4+20151223_1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/rtmpdump/2.4+20151223_1: 20 files, 443.4KB
==> Installing ffmpeg dependency: flac
==> Pouring flac-1.3.3.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/flac/1.3.3: 53 files, 2.4MB
==> Installing ffmpeg dependency: libsndfile
==> Pouring libsndfile-1.0.30.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/libsndfile/1.0.30: 49 files, 1.6MB
==> Installing ffmpeg dependency: libsamplerate
==> Pouring libsamplerate-0.1.9_1.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/libsamplerate/0.1.9_1: 28 files, 3MB
==> Installing ffmpeg dependency: rubberband
==> Pouring rubberband-1.9.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/rubberband/1.9.0: 12 files, 525.2KB
==> Installing ffmpeg dependency: sdl2
==> Pouring sdl2-2.0.12_1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/sdl2/2.0.12_1: 89 files, 4.7MB
==> Installing ffmpeg dependency: snappy
==> Pouring snappy-1.1.8.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/snappy/1.1.8: 18 files, 122.6KB
==> Installing ffmpeg dependency: speex
==> Pouring speex-1.2.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/speex/1.2.0: 21 files, 694.5KB
==> Installing ffmpeg dependency: srt
==> Pouring srt-1.4.1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/srt/1.4.1: 20 files, 3.3MB
==> Installing ffmpeg dependency: giflib
==> Pouring giflib-5.2.1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/giflib/5.2.1: 19 files, 383.3KB
==> Installing ffmpeg dependency: webp
==> Pouring webp-1.1.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/webp/1.1.0: 39 files, 2.1MB
==> Installing ffmpeg dependency: leptonica
==> Pouring leptonica-1.80.0.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/leptonica/1.80.0: 52 files, 6MB
==> Installing ffmpeg dependency: tesseract
==> Pouring tesseract-4.1.1.catalina.bottle.tar.gz
==> Caveats
This formula contains only the "eng", "osd", and "snum" language data files.
If you need any other supported languages, run `brew install tesseract-lang`.
==> Summary
🍺  /usr/local/Cellar/tesseract/4.1.1: 65 files, 29.6MB
==> Installing ffmpeg dependency: theora
==> Pouring theora-1.1.1.catalina.bottle.3.tar.gz
🍺  /usr/local/Cellar/theora/1.1.1: 97 files, 2MB
==> Installing ffmpeg dependency: x264
==> Pouring x264-r3011.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/x264/r3011: 11 files, 5.8MB
==> Installing ffmpeg dependency: x265
==> Pouring x265-3.4.catalina.bottle.1.tar.gz
🍺  /usr/local/Cellar/x265/3.4: 11 files, 35.5MB
==> Installing ffmpeg dependency: xvid
==> Pouring xvid-1.3.7.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/xvid/1.3.7: 10 files, 1.2MB
==> Installing ffmpeg
==> Pouring ffmpeg-4.3.1_1.catalina.bottle.tar.gz
🍺  /usr/local/Cellar/ffmpeg/4.3.1_1: 273 files, 54.1MB
==> Caveats
==> libffi
libffi is keg-only, which means it was not symlinked into /usr/local,
because macOS already provides this software and installing another version in
parallel can cause all kinds of trouble.

For compilers to find libffi you may need to set:
  export LDFLAGS="-L/usr/local/opt/libffi/lib"
  export CPPFLAGS="-I/usr/local/opt/libffi/include"

For pkg-config to find libffi you may need to set:
  export PKG_CONFIG_PATH="/usr/local/opt/libffi/lib/pkgconfig"

==> libtool
In order to prevent conflicts with Apple's own libtool we have prepended a "g"
so, you have instead: glibtool and glibtoolize.
==> guile
Guile libraries can now be installed here:
    Source files: /usr/local/share/guile/site/3.0
  Compiled files: /usr/local/lib/guile/3.0/site-ccache
      Extensions: /usr/local/lib/guile/3.0/extensions

Add the following to your .bashrc or equivalent:
  export GUILE_LOAD_PATH="/usr/local/share/guile/site/3.0"
  export GUILE_LOAD_COMPILED_PATH="/usr/local/lib/guile/3.0/site-ccache"
  export GUILE_SYSTEM_EXTENSIONS_PATH="/usr/local/lib/guile/3.0/extensions"
==> unbound
To have launchd start unbound now and restart at startup:
  sudo brew services start unbound
==> gnutls
If you are going to use the Guile bindings you will need to add the following
to your .bashrc or equivalent in order for Guile to find the TLS certificates
database:
  export GUILE_TLS_CERTIFICATE_DIRECTORY=/usr/local/etc/gnutls/
==> glib
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> tesseract
This formula contains only the "eng", "osd", and "snum" language data files.
If you need any other supported languages, run `brew install tesseract-lang`.
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.