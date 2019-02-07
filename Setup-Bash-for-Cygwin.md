Here are some basic `.bashrc` setup for Java development in Cygwin environment.

NOTE: The `zde` directory is my userid in Windows PC.

```
## Applications and path setup

# User application directory
APPS_DIR=/cygdrive/C/Users/zde/apps

# Setup tools executable in PATH
export PATH=$APPS_DIR/PortableGit/cmd:$PATH
export PATH=$APPS_DIR/SublimeText3:$PATH

## Java env
JDK=jdk-8u202
export JAVA_HOME="C:/Users/zde/apps/$JDK"
export PATH=$APPS_DIR/$JDK/bin:$PATH
export PATH=$APPS_DIR/apache-maven-3.6.0/bin:$PATH
export PATH=$APPS_DIR/gradle-5.1.1/bin:$PATH

## Some Cygwin+Windows utilities

# A quick editor function that auto convert Cygwin paths into Windows
e() {
	$APPS_DIR/SublimeText3/subl.exe $(cygpath -wa $@)
}

# Open Windows Explore
open() {
	explorer $(cygpath -wa $@)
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