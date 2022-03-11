It is possible to run J4R in debug mode on both ends: in R and in Java. To do this, the server must first be instantiated. The sources are located in the package directory under the ./java/ subfolder.  Create a Java project in Eclipse and import the sources. The entry point for the instantiation of the server is the <code>REnvironment</code> class in the <code>j4r.lang.codetranslator</code> package:

<img src="https://user-images.githubusercontent.com/50317186/157899971-bd228178-a67b-4027-ad75-4dc194698cbb.png" alt="EclipseREnvironment1" width="900"/>

Right click on the <code>REnvironment</code> class and choose the option "Run As" and then "Java Application". As soon as you see the message "Server started" in the console you can stop the JVM by pressing the red square button:

<img src="https://user-images.githubusercontent.com/50317186/157900010-c8155759-7cd6-4652-a573-cab8d9198134.png" alt="EclipseREnvironment2" width="900"/>

The idea is to have the <code>REnvironment</code> class listed in your debug classes so that you can configure the debug mode. 

Right click again on the <code>REnvironment</code> class and choose "Debug As" and then "Debug Configurations". Make sure the <code>REnvironment</code> class is selected under "Java Application" in the left panel. In the right panel, select the "Arguments" tab and put the following line in the "Program arguments" box:

**Until version 1.0.9** 

~~~Java
-firstcall false -ports 18011:18012 -backdoorport 50000:50001 -key 1000000 -debug on
~~~

**Since version 1.1.0**

~~~Java
-firstcall false -ports 18011:18012 -backdoorport 50000:50001 -key 1000000 -public on
~~~

<img src="https://user-images.githubusercontent.com/50317186/157900032-0650a144-3126-44c8-942c-dbb1b6ee4205.png" alt="EclipseREnvironment3" width="900"/>


Open RStudio and enter these two lines of code:

**Until version 1.0.9** 

~~~R
library(J4R)
connectToJava(port = 18011:18012, debug=T)
~~~

~~~R
[1] TRUE
>
~~~

**Since version 1.1.0** 

~~~R
library(J4R)
connectToJava(port = 18011:18012, internalPort = 50000:50001, public=T, key=1000000)
~~~

~~~R
[1] TRUE
>
~~~

You can now toggle breakpoints in both environments.  