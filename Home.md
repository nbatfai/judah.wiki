# Samu for Linux

## How to install Samu's descendants on GNU/Linux systems

### Installation of related software

Troubleshooting/FAQ

When installing link-grammar (https://github.com/opencog/link-grammar) we got the following error "_cannot find jni.h in standard location_".

Please install JDK (1.8.*.tar.gz from Oracle: http://www.oracle.com/technetwork/java/javase/downloads/index.html then extract it into the directory <path to jdk>) and set the env variables `JAVA_HOME` and `PATH`:

```
export JAVA_HOME=<path to jdk>jdk1.8.*
export PATH=$JAVA_HOME/bin:$PATH
```
Finally the variable `CPPFLAGS` should be set before typing the `./configure` command as follows: 
```
export CPPFLAGS=-I$JAVA_HOME/include
```
### Installation of Samu

Building Samu, uncomment the appropriate lines in the file CMakeLists.txt. For example, if you have CUDA installed on your system Samu may be built with CUDA support, 
```
#set(CUDA_LAYERS ON)
set(CUDA_LAYERS OFF)
```
Or, if you want to use GUI you need uncomment the following line:
```
set(DISP_CURSES ON)
#set(DISP_CURSES OFF)
```