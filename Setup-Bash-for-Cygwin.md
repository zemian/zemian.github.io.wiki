Here are some basic `.bashrc` setup for Java development in Cygwin environment.

NOTE: The `zde` directory is my userid in Windows PC.

```
# User dependent .bashrc file

# If not running interactively, don't do anything
[[ "$-" != *i* ]] && return

## Applications and path setup

# User application directory
APPS_DIR=/cygdrive/C/Users/zde/apps

# Setup tools executable in PATH
PATH=$APPS_DIR/PortableGit/cmd:$PATH
PATH=$APPS_DIR/SublimeText3:$PATH
PATH=$APPS_DIR/Ruby25-x64/bin:$PATH

## Java env
PATH=$APPS_DIR/apache-maven-3.6.0/bin:$PATH
PATH=$APPS_DIR/gradle-5.1.1/bin:$PATH
JDK=jdk-8u202
export JAVA_HOME="C:/Users/zde/apps/$JDK"
PATH=$APPS_DIR/$JDK/bin:$PATH

## Some Cygwin+Windows utilities
ppath() {
	echo "${PATH//:/$'\n'}"
}

# A quick editor function that auto convert Cygwin paths into Windows
e() {
	$APPS_DIR/SublimeText3/subl.exe $(cygpath -wa $@)
}

# Open Windows Explore
open() {
	explorer $(cygpath -wa $@)
}

# Append non-duplicated path entry
pathmunge () {
    if ! echo $PATH | /bin/egrep -q "(^|:)$1($|:)" ; then
       if [ "$2" = "after" ] ; then
          PATH=$PATH:$1
       else
          PATH=$1:$PATH
       fi
    fi
}

# Change JDK version for JAVA_HOME
cjava() {
	VER=$1
	case $VER in
	11)
	  JDK=jdk-11.0.2
	  ;;
	8)
	  JDK=jdk-8u202
	  ;;
	7)
	  JDK=jdk-7u80
	  ;;
	6)
	  JDK=jdk-6u45
	  ;;
	*)
	  echo "Invalid Java version: $VER"
	  return
	  ;;
	esac
	JAVA_HOME="C:/Users/zde/apps/$JDK"
	pathmunge $APPS_DIR/$JDK/bin
}
```

## Bash Tips

### How to print $PATH one line per entries
```
echo "${PATH//:/$'\n'}"
sed 's/:/\n/g' <<< "$PATH"
tr ':' '\n' <<< "$PATH"
perl -pe 's/:/\n/g' <<<"$PATH"
ruby -ne 'puts $_.split(":")' <<< "$PATH"
python2 -c "import os; print os.environ['PATH'].replace(':', '\n')"
python -c 'import sys; print "\n".join(sys.argv[1].split(":"))' "$PATH"
```
See https://askubuntu.com/questions/600018/how-to-display-the-paths-in-path-separately