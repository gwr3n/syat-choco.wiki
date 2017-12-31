These notes refer to a MacOS system; please refer to full installation instructions on [http://www.ibex-lib.org](http://www.ibex-lib.org).

Start a new bash shell and set environment variable `JAVA_HOME` as follows

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home

if you use a different JDK, replace `jdk1.8.0_60` as necessary.

To install Ibex, copy archives [ibex-2.3.4.tgz](http://www.ibex-lib.org/sites/default/files/ibex-2.3.4.tgz) and [ibex-java-ibex2.3.tar.gz](http://www.ibex-lib.org/sites/default/files/ibex-java-ibex2.3.tar.gz) to a local folder, e.g. `~/ibex`, set current working directory to `~/ibex` and execute

    tar xvfz ibex-2.3.4.tgz
    tar xvfz ibex-java-ibex2.3.tar.gz --directory=ibex-2.3.4/plugins

Then, set current working directory to `~/ibex/ibex-2.3.4` and configure Ibex

    ./waf configure --prefix=./lib

    ./waf configure --prefix=./lib --enable-shared --with-jni --with-java-package=org.chocosolver.solver.constraints.real

Finally, install Ibex (Ibex dynamic libraries will be created in folder `~/ibex/ibex-2.3.4/lib/lib`)

    ./waf install --prefix=./lib

If you want to uninstall Ibex, from working directory `~/ibex/ibex-2.3.4` run

    ./waf uninstall
    ./waf distclean

To launch a java class that relies on Ibex, set VM arguments as follows

    java -Djava.library.path=/Users/[username]/ibex/ibex-2.3.4/lib/lib/ [...]

alternatively, set environment variable

    DYLD_LIBRARY_PATH=/Users/[username]/ibex/ibex-2.3.4/lib/lib/

In either case, you must use an __absolute path__.