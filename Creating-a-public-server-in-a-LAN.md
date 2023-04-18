**IMPORTANT: The j4r_server library is not a production server in the sense that it does not have the security features to be exposed on the Web. It should be used as a public server only on trusted networks such as a local area network (LAN).**

There are two different ways the j4r_server library can be used as a public server. Both require the latest version of the library, which is available at [https://github.com/CWFC-CCFB/J4R_server/releases](https://github.com/CWFC-CCFB/J4R_server/releases). 



Once the j4r_server.jar file has been added to the classpath of your Java application, a public server can be created as follows:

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
