# Autotrace: javac plugin
## Why?
Needless to say that logging is quite powerful technics/approach/practice/whatever in s/w development. It's used in troubleshooting, more precisely - in problem localizing. Sometimes when you see that the expected behavior is different from the actual, you can point to troublemaker line[-s] of code immediately. More often it's not the case. It's good if the problem is reproducible and you have full access to the run-time including the ability to use debugger. What if not? In my practice the best I could do in such cases was to stare at logs. I spent over 16 years doing Java for IBM WebSphere and app.server's log files very often were the major source and starting point for localizing the issues. Especially if run-time is not your personal dev app server but some QA or sometimes even prod environment. And the more information can you harvest from the log file, the luckier you are.
## How? - Do right things from scratch
If your project (a) has established coding standards that cover the logging and (b) those standards are forced to obey then you don't need to worry. Your code (in respect to logging) very likely looks like this one:
```java
package some.pkgs;

import java.util.logging.Level;
import java.util.logging.Logger;

public class MyTraceableClass {

    private static final Logger logger = Logger.getLogger("some.pkgs.MyTraceableClass");
    
    private Object instVar = null;
    
    public MyTraceableClass(Object param) {
        logger.entering("some.pkgs.MyTraceableClass", " <init>");
        instVar = param;
        logger.exiting("some.pkgs.MyTraceableClass", "");
    }
    
    public void someMethod(String arg0) {
        logger.entering("some.pkgs.MyTraceableClass", "someMethod");
    
        logger.log(Level.FINE, "arg0=[{0}]", arg0);
    
        int iVar = arg0 == null ? -1 : arg0.length();
    
        logger.log(Level.FINE, "iVar=[{0}]", iVar);
    
        logger.exiting("some.pkgs.MyTraceableClass", "someMethod");
    }
    
    public static void main(String[] args) {
        logger.entering("some.pkgs.MyTraceableClass", "main");
    
        MyTraceableClass theTraceableObj = new MyTraceableClass(args);
        theTraceableObj.someMethod("abracadabra");
    
        logger.exiting("some.pkgs.MyTraceableClass", "main");
    }
}
```
Then if you need more info on the code execution you change logging level and go digging in the log output:
```
...
4/10/18 1:55:55 PM MDT 1 FINER main ENTRY
4/10/18 1:55:55 PM MDT 1 FINER ENTRY
4/10/18 1:55:55 PM MDT 1 FINER RETURN
4/10/18 1:55:55 PM MDT 1 FINER someMethod ENTRY
4/10/18 1:55:55 PM MDT 1 FINE someMethod arg0=[abracadabra]
4/10/18 1:55:55 PM MDT 1 FINE someMethod iVar=[11]
4/10/18 1:55:55 PM MDT 1 FINER someMethod RETURN
4/10/18 1:55:55 PM MDT 1 FINER main RETURN
...
```
## From scratch? Hmm... It's a little bit late now, isn't it? - No.

This toy project is the attempt to help with the existing source code base where the logging was not used properly. The project allows at the build time (when sources are compiled) to add entering and exiting logging statement on entry and exit points in methods and init blocks of not inner classes automatically.

The project is the plugin for Java 8 compiler. It's triggered after parsing phase is complete and AST (abstract syntax tree) is built. Then the plugin traverses the tree and:

* For each not-inner class the tree of the statement `java.util.logging.Logger __l = java.util.logging.Logger.getLogger("<fully-qualified-class-name>");` is inserted as very first statement node in the class body's tree
* For each method and init block of each not-inner class the tree of the statement `__l.entering("<fully-qualified-class-name>", "<method-name>");` is inserted as very first statement node in the method body's tree
* For each method's block node and init block node of each not-inner class the tree of the statement `__l.exiting("<fully-qualified-class-name>", "<method-name>");` is inserted
  - before each return statement node. If needed, `...exiting...` and `return` are wrapped into `{...}` block.
  - for the init blocks and void methods without explicit return at the end, the `...exiting...` is inserted as very last statement node

After AST is modified by the plugin, the compiler continues the processing of the compilation unit (source file).
### Illustration

Here is the example of what's done with your code by the plugin. Below is the Java source code file `test/test/subpkg/yp/Test02.java` : 
```java
package test.test.subpkg.yp;

public class Test02 {
    
    static Object varStat = null;
    
    static {
        varStat = "ABC";
    }
    
    Object varInst = null;

    {
        varInst = "123";
    }
    
    public void m1(Object arg) {
        if (arg == null)
            return;
        System.out.println("hi there...");
    }
}

class Test02_a {
    public Test02_a(String arg) {
        return;
    }
}
```
This file has been compiled with the use of the plugin, two `.class` files have been generated - `Test02.class` and `Test02_a.class`. Then those `.class` files have been decompiled and here the restore sources are: 
* `Test02`:
```java
package test.test.subpkg.yp;

import java.util.logging.Logger;

public class Test02 {
    public static Logger __l = Logger.getLogger("test.test.subpkg.yp.Test02");
    static Object varStat = null;
    Object varInst = null;

    public Test02() {
        __l.entering("test.test.subpkg.yp.Test02", "<instance init>");
        this.varInst = "123";
        __l.exiting("test.test.subpkg.yp.Test02", "<instance init>");
    }

    public void m1(Object arg0) {
        __l.entering("test.test.subpkg.yp.Test02", "m1");
        if (arg0 == null) {
            __l.exiting("test.test.subpkg.yp.Test02", "m1");
        } else {
            System.out.println("hi there...");
            __l.exiting("test.test.subpkg.yp", "Test02.m1");
        }
    }

    static {
        __l.entering("test.test.subpkg.yp.Test02", "<static init>");
        varStat = "ABC";
        __l.exiting("test.test.subpkg.yp.Test02", "<static init>");
    }
}
```
* `Test02_a`:
```java
package test.test.subpkg.yp;

import java.util.logging.Logger;

class Test02_a {
    public static Logger __l = Logger.getLogger("test.test.subpkg.yp.Test02_a");

    public Test02_a(String arg0) {
        __l.entering("test.test.subpkg.yp.Test02_a", "<init>");
        __l.exiting("test.test.subpkg.yp.Test02_a", "<init>");
    }
}
```
### How to use

The use is very simple.

1. Build the plugin project
2. Make sure that the plugin's jar is in the javac's classpath
3. Add one more oprion to javac command line: -Xplugin:AutoTracerPlugin
4. Compile your `.java`-s. The produced `.class`-s will have tracing code added as shown above

That's it. 
