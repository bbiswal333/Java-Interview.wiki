# JDK, JRE and JVM

### Difference between JDK, JRE and JVM?

|  JDK |   JRE |   JVM|
|---	|---	|---	|
| It stands for Java Development Kit.  	|It stands for Java Runtime Environment	|   It stands for Java Virtual Machine.	|
| It is the tool necessary to compile, document and package Java programs. | JRE refers to a runtime environment in which java bytecode can be executed.  | It is an abstract machine. It is a specification that provides run-time environment in which java bytecode can be executed.|
| Along with JRE, it includes an interpreter/loader, a compiler (javac), an archiver (jar), a documentation generator (javadoc) and other tools needed in Java development. In short, it contains JRE + development tools.| It implements the JVM (Java Virtual Machine) and provides all the class libraries and other support files that JVM uses at runtime. So JRE is a software package that contains what is required to run a Java program. Basically, it’s an implementation of the JVM which physically exists. | JVM follows three notations: Specification(document that describes the implementation of the Java virtual machine), Implementation(program that meets the requirements of JVM specification) and Runtime Instance (instance of JVM is created whenever you write a java command on the command prompt and run class). |

### Define JDK
JDK is a superset of JRE and it contains everything that is in the JRE as well as tools such as the compilers and debuggers necessary for developing applets and applications.

### JVM means? What is JVM?
A Java Virtual Machine is a runtime environment required for execution of a Java application.Every Java application runs inside a runtime instance of some concrete implementation of abstract specifications of JVM.It is JVM which is crux of 'platform independent' nature of the language.

### How is your Java program executed inside JVM?
When JVM executes a Java application, a runtime instance of JVM is born.This runtime instance invoke main() method of Java application.The main() method of an application serves as the starting point for that application's initial thread. 

The initial thread can in turn fire off other threads.This thread has a program counter(PC) and Java stack.Whenever main() method is invoked, a stack frame is pushed onto the stack, then this becomes the active stack frame.The program counter in the new Java stack frame will point to the beginning of the method.If there are more method invocations within main() method then this process of pushing new stack frame onto the stack for each method call is repeated as and when they are invoked.
 
When a method returns, the active frame is popped out from the stack and the one below becomes the active stack frame.The PC is set to the instruction after the method call and the method continues.There is only one heap corresponding to an instance of JVM and all objects created are stored here.This heap is shared by all threads created in an application.
Inside the Java virtual machine, threads come in two flavors: **daemon **and **non-daemon**. A **daemon **thread is ordinarily a thread used by the virtual machine itself, such as a thread that performs garbage collection. The application, however, can mark any threads it creates as daemon threads. The initial thread of an application--the one that begins at main()--is a **non-daemon** thread.A Java application continues to execute (the virtual machine instance continues to live) as long as any **non-daemon** threads are still running. When all **non-daemon** threads of a Java application terminate, the virtual machine instance will exit. If permitted by the security manager, the application can also cause its own demise by invoking the exit() method of class Runtime or System. When main() returns,it terminates the application's only non-daemon thread, which causes the virtual machine instance to exit.