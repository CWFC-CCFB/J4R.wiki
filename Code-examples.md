# Starting the Java server and connecting to it

~~~R
connectToJava()
~~~

~~~R    
Starting Java server...
Server started
[1] TRUE
> 
~~~

**IMPORTANT:** Since version 1.1.4, the JVM is always started in the headless mode, which means that windows and dialogs cannot be displayed. To know how to use them, see the ["Using Java dialogs and windows"](https://github.com/CWFC-CCFB/J4R/wiki/Code-examples#using-java-dialogs-and-windows) section. 

# Shutting down Java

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

# Instantiation of Java object

## Creating a single object with a basic constructor

Here, an <code>ArrayList</code> instance is created in Java and a reference is returned to the R environment and stored in <code>mySimpleJavaObject</code>.

~~~R
connectToJava()
mySimpleJavaObject <- createJavaObject("java.util.ArrayList")
mySimpleJavaObject
~~~

~~~R
[1] "java.util.ArrayList@1359777941"
>  
~~~

## Creating a single object with a parameterized constructor

Here, an <code>ArrayList</code> instance with a capacity of 3 is created, since R calls the constructor <code>ArrayList(int i)</code>. Again, a reference is returned to the R environment and stored in <code>mySimpleJavaObject</code>.

~~~R
mySimpleJavaObject <- createJavaObject("java.util.ArrayList", as.integer(3))
mySimpleJavaObject
~~~

~~~R
[1] "java.util.ArrayList@72991830"
>
~~~

## Creating many objects with a parameterized constructor

Here, three <code>ArrayList</code> instances are created with a capacity of 3, 4, and 5 respectively. The reference returned to the R environment is a <code>java.list</code> with three <code>java.object</code> instances in it.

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

# Calling Java methods

## Calling a method on a Java object

In this example, the value of 15 is added to the <code>ArrayList</code> instance that was previously created. The method add returns a boolean. Then we call the method <code>.get(0)</code> on the same object. The value of 15 is then returned to R.   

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

Because <code>mySimpleJavaObject</code> is an instance of a Java object, the $ operator can also be used instead of the <code>callJavaMethod</code> as in the following example:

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

## Calling a method several times on a Java object

The values of 15, 16, and 17 are added to the <code>ArrayList</code> instance which now has 4 elements.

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

Note that the <code>getAllValuesFromListObject</code> function makes it possible to retrieve all the elements of a <code>List</code> instance in Java. Given the aforementioned context, the function yields the same result:

~~~R
getAllValuesFromListObject(mySimpleJavaObject)
~~~

~~~R
[1] 15 15 15 16 17
> 
~~~

## Calling a method on several Java objects of the same class 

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

## Calling a method several times on many Java objects of the same class

In this example, the values of 15, 16 and 17 are added to the first, second and third <code>ArrayList</code> instances, respectively:

~~~R
myArrayLists$add(15:17)
~~~

~~~R
[1] TRUE TRUE TRUE
> 
~~~

~~~R
myArrayLists$get(as.integer(0))
~~~

~~~R
[1] 15 16 17
> 
~~~

# Static methods and Enum variables

## Instantiating an Enum variable 

In this example, the <code>Enum</code> variable <code>Species.Fagus_sylvatica</code> is instantiated. Then calling the method <code>name()</code> on this enum returns:

~~~R
beechEnum <- createJavaObject("repicea.simulation.species.REpiceaSpecies$Species", "Fagus_sylvatica")
resultNameFunction <- callJavaMethod(beechEnum, "name")
resultNameFunction
~~~

~~~R
[1] "Fagus_sylvatica"
>
~~~

**NOTE: The <code>Species</code> belongs to the repicea.jar, which is no longer included in the J4R package in versions 1.0.6 and later. Consequently, this example will not work. However, the way enum variables are instantiated in J4R is easily understood.** 

## Calling a static method

Static methods are also called through the <code>callJavaMethod</code> method except that the first argument is not a <code>java.object</code> instance but a string representing the name of the Java class. Here is an example:

~~~R
result <- callJavaMethod("java.lang.Math", "sqrt", c(3.5,4))
result
~~~

~~~R
[1] 1.870829 2.000000
> 
~~~


# Arrays

## Creating a 3x3 array of integers

Arrays are created using the <code>createJavaObject</code> function as follows:

~~~R
myArray <- createJavaObject("int", 3, 3, isArray = TRUE)
myArray
~~~

~~~R
[1] "Two-dimension array of I@840307327"
>
~~~

## Creating two one-dimension arrays

The same function can be used to create several arrays:

~~~R
myArrays <- createJavaObject("int", c(3,3), isArray = TRUE)
myArrays
~~~

~~~R 
[1] "[1] One-dimension array of I@1544595063"
[1] "[2] One-dimension array of I@1648001784"
>
~~~

## Converting an R vector or matrix to a Java array

The function <code>as.JavaArray</code> allows for the conversion of vectors and matrices into Java arrays. The <code>getAllValuesFromArray</code> function performs the back conversion. Here is an example with a vector:

~~~R
mySimpleArray <- as.JavaArray(7:9)
mySimpleArray
~~~

~~~R
[1] "One-dimension array of I@1614668074"
> 
~~~

~~~R
mySimpleArray$length
[1] 3
> 
~~~

~~~R
getAllValuesFromArray(mySimpleArray)
~~~

~~~
[1] 7 8 9
>  
~~~

The same can apply to matrices:

~~~R
m <- matrix(data = 1:6, nrow=2, ncol=3)
m
~~~

~~~R
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> 
~~~

~~~R
mySecondArray <- as.JavaArray(m)
getAllValuesFromArray(mySecondArray)
~~~

~~~R
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> 
~~~

# Iterating on maps and collections

It is not possible to declare a Java "for" loop within the R environment. However, it is possible to iterate on maps and collections through an <code>iterator</code> instance as in the following example:

~~~R
myHashTable <- createJavaObject("java.util.Hashtable")
myHashTable$put("Monday", as.integer(1))
myHashTable$put("Tuesday", as.integer(5))
myHashTable$put("Wednesday", as.integer(7))

iterator <- myHashTable$keySet()$iterator()
while(iterator$hasNext()) {
  key <- callJavaMethod(iterator, "next")
  value <- myHashTable$get(key)
  print(paste("Key:", key, "; Value:", value))
}
~~~

~~~R
[1] "Key: Tuesday ; Value: 5"
[1] "Key: Wednesday ; Value: 7"
[1] "Key: Monday ; Value: 1"
> 
~~~

Note that calling the <code>next</code> method of the <code>Iterator</code> class through the <code>$</code> operator (e.g. <code>myIterator$next()</code>) is misinterpreted by the R interpreter (see [Known issues](https://github.com/CWFC-CCFB/J4R/wiki/Code-examples#calling-the-next-method-in-java-using-the--operator)). A workaround consists of using the <code>callJavaMethod</code> function instead.


# Using Java dialogs and windows

Since version 1.1.4, J4R instantiates the Java Virtual Machine in headless model, that is with no graphic display. Running the following code:

~~~R
nullComponent <- createJavaObject("java.awt.Component", isNullObject = T)
callJavaMethod("javax.swing.JOptionPane", "showConfirmDialog",
                  nullComponent,
                  "Did you see the jabberwock?",
                  "Question?",
                  getJavaField("javax.swing.JOptionPane", "YES_NO_OPTION"),
                  getJavaField("javax.swing.JOptionPane", "QUESTION_MESSAGE"))
~~~
will inevitably throw a Headless exception:

~~~R
Error in .checkForExceptionInCallback(callback) : 
java.awt.HeadlessException 
> 
~~~

To instantiate a standard (non headless) JVM, the argument headless must be set to false in the <code>connectToJava</code> function. The following code ensures that the dialog will be displayed provided that the JVM accepts a standard (non headless) configuration:

~~~R
connectToJava(headless = F)
nullComponent <- createJavaObject("java.awt.Component", isNullObject = T)
callJavaMethod("javax.swing.JOptionPane", "showConfirmDialog",
                  nullComponent,
                  "Did you see the jabberwock?",
                  "Question?",
                  getJavaField("javax.swing.JOptionPane", "YES_NO_OPTION"),
                  getJavaField("javax.swing.JOptionPane", "QUESTION_MESSAGE"))
~~~




# Known issues

## Calling String methods on class names fails in J4R

The following code will fail:
~~~R
callJavaMethod("java.util.ArrayList", "trim")
~~~

~~~R
Error in .checkForExceptionInCallback(callback) : 
java.lang.NoSuchMethodException: java.util.ArrayList.trim()
>
~~~

Given that the first argument of the function matches a class name, J4R looks for a static <code>trim</code> method within the <code>ArrayList</code> class. The only workaround consists of using the appropriate R functions to work on such a character string.

## Calling the <code>next</code> method in Java using the <code>$</code> operator

The following code will fail:
~~~R
myHashTable <- createJavaObject("java.util.Hashtable")
myHashTable$put("Monday", as.integer(1))
myHashTable$put("Tuesday", as.integer(5))
myHashTable$put("Wednesday", as.integer(7))

iterator <- myHashTable$keySet()$iterator()
while(iterator$hasNext()) {
  key <- iterator$next()
  value <- myHashTable$get(key)
  print(paste("Key:", key, "; Value:", value))
}
~~~

~~~R
Error: unexpected 'next' in:
"while(iterator$hasNext()) {
    key <- iterator$next"
>
~~~

The <code>next</code> word is a reserved word in R and it seems the R interpreter gets confused here. A workaround consists of replacing 

~~~R
  key <- iterator$next()
~~~
 
by

~~~R
  key <- callJavaMethod(iterator, "next")
~~~


