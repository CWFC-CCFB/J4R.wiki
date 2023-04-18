**IMPORTANT: The j4r_server library is not a production server in the sense that it does not have the security features to be exposed on the Web. It should be used as a public server only on trusted networks such as a local area network (LAN).**

There are two different ways the j4r_server library can be used as a public server. Both require the latest version of the library, which is available at [https://sourceforge.net/projects/repiceasource/files/java%20library/](https://sourceforge.net/projects/repiceasource/files/java%20library/). 

## Using j4r_server from a Java application

You need to add the j4r_server.jar file to the class path of your Java application. Once this is done, a public server can be created as follows:

~~~Java
Object myMainInstance = new ArrayList();  // here change the constructor of ArrayList for that of the application
ServerConfiguration servConf = new ServerConfiguration(1, 10, new int[] {18000}, new int[] {50000,50001}, 212);
JavaGatewayServer server = new JavaGatewayServer(servConf, myMainInstance);
server.startApplication();
...
server.requestShutdown();  // shutdown the server when the clients are done
~~~

Here, the arguments of the constructor of the ServerConfiguration class specify

* 1: only one client can connect at a time;
* 10: a maximum of ten clients can be waiting for a connection;
* 18000: the port through which the code is translated from R to Java;
* 50000: the emergency port for interruption;
* 50001: the garbage collection port;
* 212: a simple token for authentication.  

This instance of ServerConfiguration is passed to the constructor of the JavaGatewayServer class as well as an instance of the application.
    
On the R end, the connection to this public server goes like this:

~~~R
require(J4R)
connectToJava(port = 18000, internalPort = 50000:50001, public=T, key=212)

obj <- getMainInstance()
obj$add(5)  ## just as a test 

shutdownClient()
~~~

In the previous example, it is assumed that the server is running on the local host and that the main instance is an ArrayList object. If the server is running on a remote host, the additional argument "host=" is needed in the connectToJava function:

~~~R
require(J4R)
connectToJava(host="192.168.0.194", port = 18000, internalPort = 50000:50001, public=T, key=212)
~~~

## Running j4r_server as a Java application

The j4r_server library can be run as the main application with the existing Java application being specified in the class path. The server can be started as follows:

~~~
java -cp j4r_server.jar j4r.app.Startup -ports 0 -backdoorports 0:0 -public on 
~~~ 

Setting the ports to 0 allows Java to randomly select ports that are available. The server should start with the following information: 

~~~
> java -cp j4r_server.jar j4r.app.Startup -ports 0 -backdoorports 0:0 -public on 
Security key is set to 2070283322
Listening to port 58220
Emergency port is 58221
Garbage collection port is 58222
Apr 18, 2023 11:28:40 AM j4r.net.server.AbstractServer startReceiverThread
INFOS: Server started
~~~

The application can be accessed through the j4r_server application through the class path declaration. For instance, if the classes of a Java application are in the "bin" folder, then it can be integrated as follows:

~~~
java -cp myAppPath/class;j4r_server.jar j4r.app.Startup -ports 0 -backdoorports 0:0 -public on 
~~~ 

More information on the class path declaration can be found at [https://docs.oracle.com/javase/7/docs/technotes/tools/windows/classpath.html](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/classpath.html). 

