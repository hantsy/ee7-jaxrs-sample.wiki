
#Prerequiste

##Java 8

Java 8 is required, Oracle Java 8 is recommended. Go to [Oracle Java website](http://java.oracle.com) to download it and install into your system. 
 
Optionally, you can set **JAVA\_HOME** environment variable and add *&lt;JDK installation dir>/bin* in your **PATH** environment variable.

##Apache Maven 3

Download the latest Apache Maven from [http://maven.apache.org](http://maven.apache.org), and uncompress it into your local system. 

Optionally, you can set **M2\_HOME** environment varible, and also do not forget to append *&lt;Maven Installation dir>/bin* your **PATH** environment variable.  

##Wildfly 10

Download a copy of Wildfly from [Wildfly website](httpw://www.wildfly.org), the latest version is 10.0.0.Final.

Extract the files into your local syste.

Setup JBOSS_HOME environment variable, the location points to the Wildfly root folder.

##JBoss Developer Studio

JBoss Developer Studio is a Java EE integrated development environment based on Eclipse. 

You can download a copy of JBoss Developer Studio from [JBoss.org](http://jboss.org), at the moment I am writing this post, the latest version is 9.0.GA. 

Install the jar via `java -jar` command.

    java -jar jdevstudio-xxx.jar
	
It will start the Installer which will guide you to install the JBoss Developer Studio into your local system step by step.

Or install the **JBoss Tools** from Eclipse Market.

1. Download a copy of **Eclipse Java EE Bundle** from [eclipse.org](http://eclipse.org), then extract the files into your local system.
2. Start **Eclipse IDE**.
3. Open **Eclipse Market** from **Help** menu.
4. Search **JBoss Tools** and click **install** button to install it into your Eclipse IDE.

Both way you will get the JBoss development tools installed.  I will call development tools **IDE** either you are using JBoss Developer Studio or you are using a Eclipse+JBoss Tools plugin.

But we are using Maven as build tools, so you can use your favorite IDE.
