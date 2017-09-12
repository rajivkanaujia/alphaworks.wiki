# Install Ant using Homebrew #

## Run following command on Terminal ##


```
    $ brew update
    $ brew install ant
```

The response will be similar to one below. Note the location of "ant",


```
    ==> Downloading https://homebrew.bintray.com/bottles/ant-1.10.1.sierra.bottle.tar.gz
    ######################################################################## 100.0%
    ==> Pouring ant-1.10.1.sierra.bottle.tar.gz
    ==> Using the sandbox
    🍺  /usr/local/Cellar/ant/1.10.1: 1,628 files, 36.8MB
```

## Check location of ant ##

```
    $ which ant
    /usr/local/bin/ant
```


## Check the version using ant ##

```
    $ ant -version
    Apache Ant(TM) version 1.10.1 compiled on February 2 2017
```


## Configure .bash_profile ##

```
    export ANT_HOME=/usr/local/Cellar/ant/1.10.1
    export PATH=${PATH}:${ANT_HOME}/bin
```

# Handling errors #

## Error at -version command ##


```
    $ ant -version
    Error: Could not find or load main class org.apache.tools.ant.launch.Launcher
```

Run command like

```
    $ ant --execdebug
    exec "$JAVACMD"  -classpath "$LOCALCLASSPATH" -Dant.home="$ANT_HOME" -Dant.library.dir="$ANT_LIB"  org.apache.tools.ant.launch.Launcher  -cp "$CLASSPATH"  "-lib" "/usr/local/share/ant"
    Error: Could not find or load main class org.apache.tools.ant.launch.Launcher
```

Try to use command like one mentioned below to see how the variables resolve. 

```
    $ echo exec "$JAVACMD"  -classpath "$LOCALCLASSPATH" -Dant.home="$ANT_HOME" -Dant.library.dir="$ANT_LIB"  org.apache.tools.ant.launch.Launcher  -cp "$CLASSPATH"  "-lib" "/usr/local/share/ant"
```

You will find some of the variables are not getting resolved. So add them in the `.bash_profile`


```
    export JAVACMD=${JAVA_HOME}/bin/java
    export LOCALCLASSPATH=${ANT_HOME}/libexec/lib/ant-launcher.jar
    export ANT_LIB=org.apache.tools.ant.launch.Launcher 
```

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.