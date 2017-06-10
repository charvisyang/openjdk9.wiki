OpenJDK9 can build using the latest Xcode, so it's easier than OpenJDK8 build.

# Download openjdk9
```
hg clone http://hg.openjdk.java.net/jdk9/jdk9 openjdk9
cd openjdk9
bash get_source.sh
```

# Setup freetype
`brew install freetype`

-refer to https://github.com/richdyang/openjdk8u/wiki/Build-OpenJDK8u-on-Mac-OSX-EI-Captain#setup-freetype-

# Build jdk
```
bash configure --with-freetype-include=/usr/local/include/freetype2 --with-freetype-lib=/usr/local/lib --with-debug-level=slowdebug --with-native-debug-symbols=internal --disable-warnings-as-errors SEPARATED_DEBUGINFO_FILES=false
make images
```