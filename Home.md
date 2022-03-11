# The J4R package for R

## References
Fortin, M. 2020. Executing native Java code in R: an approach based on a local server. PeerJ Computer Science 6:e300. DOI: [10.7717/peerj-cs.300](https://doi.org/10.7717/peerj-cs.300).

Fortin, M. 2020. Package J4R. Version 1.0.9-196. [PDF documentation](https://github.com/CWFC-CCFB/J4R/files/8232167/J4R_1.0.9-196.pdf).

Fortin, M. 2020. Package J4R. Version 1.0.8. [PDF documentation](https://github.com/CWFC-CCFB/J4R/files/8232174/J4R_1.0.8.pdf).

Fortin, M. 2020. Package J4R. Version 1.0.7. [PDF documentation](https://github.com/CWFC-CCFB/J4R/files/8232177/J4R_1.0.7.pdf).

## Introduction

The J4R package is meant to provide a connection to Java from the R environment. Java runs on a private or a public server implemented through the j4r library  and a socket connection enables the communication with the R environment. References to objects created in the Java environment are returned to the R environment as java.object instances. The package functions are divided into two categories. The basic functions that enables the connection with the Java server are:

* <code>connectToJava</code>: It starts the local server and creates a socket connection.
* <code>createJavaObject</code>: The function calls the constructor of a particular class, creates the object in the Java environment and returns a reference to the R environment.
* <code>callJavaMethod</code>: It calls a method on a particular object and returns either nothing (void), a primitive type (integer, double, character), or a reference to a Java object.
* <code>callJavaGC</code>: This function synchronizes Java with the R environment. References that have been deleted in the R environment are then deleted in Java.
* <code>shutdownJava</code>: Shut down the local server and close the socket connection.  THIS FUNCTION IS DEPRECATED SINCE VERSION 1.1.0. Use function shutdownClient instead.
* <code>shutdownClient</code>: Shut down the client and close the socket connection.  THIS FUNCTION REPLACES shutdownJava SINCE VERSION 1.1.0. If the server is a public one, it keeps running. If the server is private, then it is shut down.
* <code>getClassLoaderPaths</code>: Return the paths of the system classloader in the Java environment. 
* <code>getMemorySettings</code>: Return the maximum, the total and the free memory of the Java Virtual Machine in Mb.
* <code>addToClassPath</code>: Dynamically add a JAR file or a directory to the classpath.
* <code>getJavaVersion</code>: Return the Java version.
* <code>setJavaPath</code>: Set the path to Java. If the path has not been set, J4R relies on the OS path.

Additional functions make the use of the aforementioned functions easier:

* <code>as.JavaArray</code>: Convert an R vector or matrix into a Java array.
* <code>getAllValuesFromArray</code>: Convert a Java array into an R vector or matrix.
* <code>getAllValuesFromListObject</code>: Return all the elements of a Java instance of List.
* <code>is.JavaArray</code>: Return a logical that takes the value of TRUE if the java.object instance represents an array.

The package implements the concept of vectors that is typical from R. The user can pass a vector of integers to a particular Java method, which will be iteratively applied on each integer of the vector. If the method returns something, then a vector of primitive type or Java objects will be returned to the R environment. 

## Requirements

To properly work, the J4R package requires that Java 8 (or later) is installed on your computer. To make sure that Java is installed and it is in the path of your system, you can open a command line (in Windows) or a terminal (in Linux) and enter the following instruction:

~~~linux
$ java
~~~

If you get something like this:

<img src="https://user-images.githubusercontent.com/50317186/157876211-3e0d08b1-12ae-4ebc-86a9-556df7f959cc.jpg" alt="TerminalJava" width="500"/>

it means that Java is in the path of your OS. Otherwise, you might have to install Java on your computer. Please visit [Java 8 website](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) and download the appropriate installer.

In the version 1.0.7 and later, the package also implements the function <code>getJavaVersion</code> which checks whether Java is installed and returns the Java version. 

## How it works

### Instantiating a private local server

It is most basic form, the J4R package instantiates a private server on the local host machine. The Java server is implemented as a runnable jar file included in the J4R package. This jar file is repicea.jar in versions prior to 1.0.6 and j4r.jar in versions 1.0.6 and later. 

When the user first connects to the Java server, J4R runs the runnable jar. The jar starts a local server that waits for a socket connection to be established. The R environment then sets the connection with the Java server and commands are passed to the Java environment as character strings. Java returns either primitive types or references to java objects (java.object instances in R). 

To avoid having a loose server running indefinitely, the onUnload and onDetach functions were specified in the J4R package so that the server is automatically shutted down when the package is detached or unloaded. Moreover, if the socket connection is severed, the server automatically shuts down.

An advantage of using J4R compared to a Java Native Interface (JNI) approach is that the call to Java methods is less restrictive. In J4R, you do not have to specify the return type of the Java method. Moreover, a score algorithm is implemented so that the parameter types do not have to perfectly match those of the methods. For instance, if class B extends class A and class C declares the method: 

~~~Java
public class C {

    public void doThis(A objectFromClassA) {}

}
~~~

then the score algorithm will identify this method as a possible matching method even though the parameter type is an instance of class B. If there are more than one possible matching method, the algorithm will choose the one that is the nearest in terms of class. For instance, if the aforementioned class C declares two methods:

~~~Java
public class C {

    public void doThis(A objectFromClassA) {}

    public void doThis(B objectFromClassB) {}

}
~~~

and the parameter type is an instance of class B, then the algortihm will return two possible matching methods. However, because doThis(B objectFromClassB) is closer to the parameter type, it will be preferred over the method doThis(A objectFromClassA).

### Connection to a public server

Since version 1.1.0, additional features have been implemented in the J4R package and the Java library j4r.jar, so that it is now possible to connect to public servers hosting Java applications. Here, the term "public" means that the Java application might be accessed by many clients and that the server keeps running when the connections with the clients are closed. The Java application must include the Java library j4r.jar in its classpath and started prior to initiating a connection through the J4R package. An example is provided below in the section  ["Creating a public server and getting connecting to it"](https://github.com/CWFC-CCFB/J4R/wiki/Home/#creating-a-public-server-and-getting-connected-to-it). **IMPORTANT: The j4r java library does not contain a production server. It should never be used on a public network accessible from the web as its security features are not good enough to prevent hacker attacks. However, it can be used on a local area network (LAN).**

When dealing with a public server, some functions are altered as follows:

Function | Private server | Public server
---------- | ---------- | ---------- 
<code>shutdownJava</code> (deprecated) | Shut both the client and the server down | Shut down the client but not the server
<code>shutdownClient</code> (replaces the <code>shutdownJava</code> function) | Shut both the client and the server down | Shut down the client but not the server
<code>getClassLoaderPaths</code> | Return the paths of the system classloader in the Java environment | Throw an exception
<code>addToClassPath</code>| Dynamically add a JAR file or a directory to the classpath | Throw an exception
<code>setJavaPath</code> | Set the path to Java on the local host | No effect


## How to install the J4R package

J4R has been tested on Linux and Windows. To install the latest release version, you can copy and paste this line of code in your R console:

~~~R
install.packages("https://sourceforge.net/projects/repiceasource/files/latest", repos = NULL,  type="source")
~~~

or altenatively, you can download the latest version from the repository (which can be a pre-release version though):

~~~R
library(remotes)
install_github("CWFC-CCFB/J4R")
~~~

~~~R
Installing package into ‘/home/donenrique/R/x86_64-pc-linux-gnu-library/3.4’
(as ‘lib’ is unspecified)
trying URL 'https://sourceforge.net/projects/repiceasource/files/latest'
Content type 'application/x-gzip' length 3242230 bytes (3.1 MB)
==================================================
downloaded 3.1 MB

* installing *source* package ‘J4R’ ...
** R
** inst
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (J4R)
> 
~~~

## Examples

### Java environment

#### Starting the Java server and connecting to it

~~~R
connectToJava()
~~~

~~~R    
Starting Java server...
Server started
[1] TRUE
> 
~~~

#### Shutting down Java

The server is shutted down through the <code>shutdownJava</code> function: 

~~~R
shutdownJava()
~~~

~~~R
Closing connections and removing sockets...
Shutting down application...
Done.
> 
~~~

### Instantiation of Java object

#### Creating a single object with a basic constructor

Here, an <code>ArrayList</code> instance is created in Java and a reference is returned to the R environment and stored in mySimpleJavaObject.

~~~R
connectToJava()
mySimpleJavaObject <- createJavaObject("java.util.ArrayList")
mySimpleJavaObject
~~~

~~~R
[1] "java.util.ArrayList@1359777941"
>  
~~~

#### Creating a single object with a parameterized constructor

Here, an ArrayList instance with a capacity of 3 is created, since R calls the constructor ArrayList(int i). Again, a reference is returned to the R environment and stored in mySimpleJavaObject.

~~~R
mySimpleJavaObject <- createJavaObject("java.util.ArrayList", as.integer(3))
mySimpleJavaObject
~~~

~~~R
[1] "java.util.ArrayList@72991830"
>
~~~

#### Creating many objects with a parameterized constructor

Here, three ArrayList instances are created with a capacity of 3, 4, and 5 respectively. The reference returned to the R environment is a java.list with three java.object instances in it.

~~~R
myArrayLists <- createJavaObject("java.util.ArrayList", 3:5)
myArrayLists
~~~

~~~R
[1] "[1] java.util.ArrayList@1835591298"
[1] "[2] java.util.ArrayList@2137926115"
[1] "[3] java.util.ArrayList@1856863407"
>  
~~~

### Calling Java methods

#### Calling a method on a Java object

In this example, the value of 15 is added to the ArrayList instance that was previously created. The method add returns a boolean. Then we call the method .get(0) on the same object. The value of 15 is then returned to R.   

~~~R
callJavaMethod(mySimpleJavaObject, "add", 15)
~~~

~~~R
[1] TRUE
>
~~~

~~~R
callJavaMethod(mySimpleJavaObject, "get", as.integer(0))
~~~

~~~
[1] 15
>
~~~

Because mySimpleJavaObject is an instance of a Java object, the $ operator can also be used instead of the callJavaMethod as in the following example:

~~~R
mySimpleJavaObject$add(15)
~~~

~~~R
[1] TRUE
> 
~~~

~~~R
mySimpleJavaObject$get(as.integer(0))
~~~

~~~R
[1] 15
>
~~~

#### Calling a method several times on a Java object

The values of 15, 16, and 17 are added to the ArrayList instance which now has 4 elements.

~~~R
callJavaMethod(mySimpleJavaObject, "add", 15:17)
~~~

~~~R
[1] TRUE TRUE TRUE
> 
~~~

The following code returns those four elements:

~~~R
callJavaMethod(mySimpleJavaObject, "get", 0:4)
~~~

~~~R
[1] 15 15 15 16 17
>
~~~

Note that the <code>getAllValuesFromListObject</code> function makes it possible to retrieve all the elements of a List instance in Java. Given the aforementioned context, the function yields the same result:

~~~R
getAllValuesFromListObject(mySimpleJavaObject)
~~~

~~~R
[1] 15 15 15 16 17
> 
~~~

#### Calling a method on several Java objects of the same class 

In this example, the value of 15 is added to each <code>ArrayList</code> instance contained in <code>myArrayLists</code>. Then the <code>get</code> method is called on the three <code>ArrayList</code> instances. Finally, the elements of the three <code>ArrayList</code> instances are removed through the <code>clear</code> method.

~~~R
callJavaMethod(myArrayLists, "add", 15)
~~~

~~~R
[1] TRUE TRUE TRUE
> 
~~~

~~~R
callJavaMethod(myArrayLists, "get", as.integer(0))
~~~

~~~R
[1] 15 15 15
>
~~~

~~~R
callJavaMethod(myArrayLists, "clear")
~~~

Equivalently, all these methods can be invoked using the $ operator:

~~~R
myArrayLists$add(15)
~~~

~~~R
[1] TRUE TRUE TRUE
>
~~~

~~~R
myArrayLists$get(as.integer(0))
~~~

~~~R
[1] 15 15 15
>
~~~

~~~R
myArrayLists$clear()
~~~

#### Calling a method several times on many Java objects of the same class

In this example, the values of 15, 16 and 17 are added to the first, second and third ArrayList instances, respectively:

~~~R
> myArrayLists$add(15:17)
[1] TRUE TRUE TRUE
> myArrayLists$get(as.integer(0))
[1] 15 16 17
> 
~~~

### Static methods and Enum variables

#### Instantiating an Enum variable 

 In this example, the Enum variable Species.Fagus_sylvatica is instantiated. Then calling the method name() on this enum returns:

~~~R
> beechEnum <- createJavaObject("repicea.simulation.species.REpiceaSpecies$Species", "Fagus_sylvatica")
> resultNameFunction <- callJavaMethod(beechEnum, "name")
> resultNameFunction
[1] "Fagus_sylvatica"
>
~~~

**NOTE: Since the repicea.jar is discontinued in version 1.0.6 and later, this example will not work. However, the way to instantiate enum is easily understood.** 

#### Calling a static method

Static methods are also called through the callJavaMethod method except that the first argument is not a java.object instance but a string representing the name of the Java class. Here is an example:

~~~R
> result <- callJavaMethod("java.lang.Math", "sqrt", c(3.5,4))
> result
[1] 1.870829 2.000000
> 
~~~


### Arrays

#### Creating a 3x3 array of integers

Arrays are created using the createJavaObject function as follows:

~~~R
> myArray <- createJavaObject("int", 3, 3, isArray = TRUE)
> myArray
[1] "Two-dimension array of I@840307327"
>
~~~

#### Creating two one-dimension arrays

The same function can be used to create several arrays:

~~~R
> myArrays <- createJavaObject("int", c(3,3), isArray = TRUE)
> myArrays
[1] "[1] One-dimension array of I@1544595063"
[1] "[2] One-dimension array of I@1648001784"
>
~~~

#### Converting an R vector or matrix to a Java array

The function as.JavaArray allows for the conversion of vectors and matrices into Java arrays. The getAllValuesFromArray function performs the back conversion. Here is an example with a vector:

~~~R
> mySimpleArray <- as.JavaArray(7:9)
> mySimpleArray
[1] "One-dimension array of I@1614668074"
> mySimpleArray$length
[1] 3
> getAllValuesFromArray(mySimpleArray)
[1] 7 8 9
>  
~~~

The same can apply to matrices:

~~~R
> m <- matrix(data = 1:6, nrow=2, ncol=3)
> m
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> mySecondArray <- as.JavaArray(m)
> getAllValuesFromArray(mySecondArray)
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> 
~~~

## Debugging J4R with Eclipse

It is possible to run J4R in debug mode on both ends: in R and in Java. To do this, the server must first be instantiated. The sources are located in the package directory under the ./java/ subfolder.  Create a Java project in Eclipse and import the sources. The entry point for the instantiation of the server is the REnvironment class in the j4r.lang.codetranslator package:

[[img src=EclipseREnvironment1.png width="900"]]

Right click on the REnvironment class and choose the option "Run As" and then "Java Application". As soon as you see the message "Server started" in the console you can stop the JVM by pressing the red square button:

[[img src=EclipseREnvironment2.png width="900"]]

The idea is to have the REnvironment class listed in your debug classes so that you can configure the debug mode. 

Right click again on the REnvironment class and choose "Debug As" and then "Debug Configurations". Make sure the REnvironment class is selected under "Java Application" in the left panel. In the right panel, select the "Arguments" tab and put the following line in the "Program arguments" box:

**Until version 1.0.9** 

~~~Java
-firstcall false -ports 18011:18012 -backdoorport 50000:50001 -key 1000000 -debug on
~~~

**Since version 1.1.0**

~~~Java
-firstcall false -ports 18011:18012 -backdoorport 50000:50001 -key 1000000 -public on
~~~


[[img src=EclipseREnvironment3.png width="900"]]

Open RStudio and enter these two lines of code:

**Until version 1.0.9** 

~~~R
> library(J4R)
> connectToJava(port = 18011:18012, debug=T)
[1] TRUE
>
~~~

**Since version 1.1.0** 

~~~R
> library(J4R)
> connectToJava(port = 18011:18012, internalPort = 50000:50001, public=T, key=1000000)
[1] TRUE
>
~~~

You can now toggle breakpoints in both environments.  

## Creating a public server and getting connected to it

Download the latest j4r Java library [here](https://sourceforge.net/projects/repiceasource/files/java%20library/). Once the j4r.jar file has been added to the classpath of the Java application, a public server can be created as follows:

~~~Java
Object myMainInstance = new ArrayList();  // here change the constructor of ArrayList for that of the application
ServerConfiguration servConf = new ServerConfiguration(1, 10, new int[] {18000,18001}, new int[] {50000,50001}, 212);
JavaGatewayServer server = new JavaGatewayServer(servConf, myMainInstance);
server.startApplication();
...
server.requestShutdown();  // shutdown the server when the clients are done
~~~

Here, the constructor of the ServerConfiguration class specifies the two ports 18000 and 18001 for code translation between R and Java, two other ports, 50000 and 50001, for garbage collection and emergency interruptions as well as a simple token, 212, for authentication.  This instance of ServerConfiguration is passed to the constructor of the JavaGatewayServer class as well as an instance of the application.
    
On the R end, the connection to this public server goes like this:

~~~R
require(J4R)
connectToJava(port = 18000:18001, internalPort = 50000:50001, public=T, key=212)

obj <- getMainInstance()
obj$add(5)  ## just as a test 

shutdownClient()
~~~

In the previous example, it is assumed that the server is running on the local host and that the main instance is an ArrayList object. If the server is running on a remote host, the additional argument "host=" is needed in the connectToJava function:

~~~R
require(J4R)
connectToJava(host="192.168.0.194", port = 18000:18001, internalPort = 50000:50001, public=T, key=212)
~~~

# Some projects using J4R
Here are some projects using J4R:

Project | Description | Link
---------- | ---------- | ----------  
CAT | A carbon accounting tool for forests | https://sourceforge.net/p/lerfobforesttools/wiki/CAT/
Nodus | A transportation network modeling software |  http://nodus.uclouvain.be

# Version history

Date | Version released | REpicea revision | Features and fixed bugs | Comments
---------- | ---------- | ---------- | ---------- | ------ 
2022-01-21 | [1.1.1-228](https://sourceforge.net/projects/repiceasource/files/J4R_1.1.1-228.tar.gz) | n/a | | Complying with Java 17
2021-08-17 | [1.1.0-224](https://sourceforge.net/projects/repiceasource/files/J4R_1.1.0-224.tar.gz) | n/a | Bug [#63](https://sourceforge.net/p/repiceasource/tickets/63/) | Minor bug fixed
2021-06-03 | [1.1.0-223](https://sourceforge.net/projects/repiceasource/files/J4R_1.1.0-223.tar.gz) | n/a | Bug [#62](https://sourceforge.net/p/repiceasource/tickets/62/) | Minor bug fixed
2021-05-11 | [1.1.0-222](https://sourceforge.net/projects/repiceasource/files/J4R_1.1.0-222.tar.gz) | n/a  | Features  [#56](https://sourceforge.net/p/repiceasource/tickets/56/), [#57](https://sourceforge.net/p/repiceasource/tickets/57/) and Bugs [#55](https://sourceforge.net/p/repiceasource/tickets/55/), [#58](https://sourceforge.net/p/repiceasource/tickets/58/), [#59](https://sourceforge.net/p/repiceasource/tickets/59/), [#60](https://sourceforge.net/p/repiceasource/tickets/60/) | Allowing for public servers, 32-bit version of j4r.jar is now deprecated.
2021-04-23 | [1.0.9-201](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.9-201.tar.gz) | n/a | Feature [#49](https://sourceforge.net/p/repiceasource/tickets/49/) and Bugs [#48](https://sourceforge.net/p/repiceasource/tickets/48/), [#50](https://sourceforge.net/p/repiceasource/tickets/50/), [#51](https://sourceforge.net/p/repiceasource/tickets/51/), and [#52](https://sourceforge.net/p/repiceasource/tickets/52/) | Some bugs related to finalizers and hash collision have been fixed. J4R now works with working directories that contain spaces.
2020-07-24 | [1.0.8](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.8.tar.gz) | n/a | Features [#34](https://sourceforge.net/p/repiceasource/tickets/34/), [#37](https://sourceforge.net/p/repiceasource/tickets/37/), [#40](https://sourceforge.net/p/repiceasource/tickets/40/), [#41](https://sourceforge.net/p/repiceasource/tickets/41/), [#42](https://sourceforge.net/p/repiceasource/tickets/42/), [#44](https://sourceforge.net/p/repiceasource/tickets/44/), [#45](https://sourceforge.net/p/repiceasource/tickets/45/), [#47](https://sourceforge.net/p/repiceasource/tickets/47/) and Bugs [#35](https://sourceforge.net/p/repiceasource/tickets/35/), [#36](https://sourceforge.net/p/repiceasource/tickets/36/), [#38](https://sourceforge.net/p/repiceasource/tickets/38/), [#39](https://sourceforge.net/p/repiceasource/tickets/39/), [#46](https://sourceforge.net/p/repiceasource/tickets/46/) | The connection is now secured. The port selection is automated so that different R sessions can create their own Java server. The multithreading is now possible as well as code completion for java.object and java.list instances.
2020-04-13 | [1.0.7](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.7.tar.gz) | n/a | Bug [#28](https://sourceforge.net/p/repiceasource/tickets/28/) and Features [#30](https://sourceforge.net/p/repiceasource/tickets/30/), [#31](https://sourceforge.net/p/repiceasource/tickets/31/) and [#32](https://sourceforge.net/p/repiceasource/tickets/32/) |  
2020-04-02 | [1.0.6](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.6.tar.gz) | n/a | Features [#26](https://sourceforge.net/p/repiceasource/tickets/26/) and [#27](https://sourceforge.net/p/repiceasource/tickets/27/) | The use of the repicea library is discontinued. The essential classes for running the Java server are now packaged in the j4r.jar file. 
2020-03-13 | [1.0.5](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.5.tar.gz) | 601 | Features [#24](https://sourceforge.net/p/repiceasource/tickets/24/) and [#25](https://sourceforge.net/p/repiceasource/tickets/25/) | Classpath can be dynamically changed and J4R is now compatible with Java 8, 11 and 13 
2020-01-17      | [1.0.4](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.4.tar.gz)     |  589  | Features [#13](https://sourceforge.net/p/repiceasource/tickets/13/), [#14](https://sourceforge.net/p/repiceasource/tickets/14/), [#15](https://sourceforge.net/p/repiceasource/tickets/15/), [#16](https://sourceforge.net/p/repiceasource/tickets/16/) and [#19](https://sourceforge.net/p/repiceasource/tickets/19/) and Bugs [#11](https://sourceforge.net/p/repiceasource/tickets/11/), [#17](https://sourceforge.net/p/repiceasource/tickets/17/), [#18](https://sourceforge.net/p/repiceasource/tickets/18/), [#20](https://sourceforge.net/p/repiceasource/tickets/20/), [#21](https://sourceforge.net/p/repiceasource/tickets/21/) and [#22](https://sourceforge.net/p/repiceasource/tickets/22/) fixed |
2019-12-10      | [1.0.3](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.3.tar.gz)       | 576  | Bug [#12](https://sourceforge.net/p/repiceasource/tickets/12/) fixed |
2019-11-04      | [1.0.2](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.2.tar.gz)       | 576 | Work around Bug [#11](https://sourceforge.net/p/repiceasource/tickets/11/) and refactoring in REpicea classes |  
2019-07-24      | [1.0.1](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.1.tar.gz)   | 542    | Feature [#10](https://sourceforge.net/p/repiceasource/tickets/10/) and Bug [#9](https://sourceforge.net/p/repiceasource/tickets/9/) fixed |  
2019-04-16      | [1.0.0](https://sourceforge.net/projects/repiceasource/files/J4R_1.0.0.tar.gz) |  502   |  | First stable version 
