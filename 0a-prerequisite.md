
# Prerequiste

## Java 8

Java 8 is required, you can select OpenJDK or Oracle Java 8.

Under linux system, OpenJDK is easy to install via system package manage tools.

	apt-get install openjdk-8				//debian or ubuntu
	yum install java-1.8.0-openjdk-devel	//redhat

For Windows, Redhat have just released OpenJDK 8 for Windows 8+. Download a copy of [OpenJDK 8 from Redhat Developers website](http://developers.redhat.com/products/openjdk/overview/) and install it into your system. 

For most of users, Oracle Java 8 is highly recommended. Go to [Oracle Java website](http://java.oracle.com) to download it and install into your system. 
 
Optionally, you can set **JAVA\_HOME** environment variable and add *&lt;JDK installation dir>/bin* in your **PATH** environment variable.

##Apache Maven 3

Download the latest Apache Maven from [http://maven.apache.org](http://maven.apache.org), and uncompress it into your local system. 

Optionally, you can set **M2\_HOME** environment varible, and also do not forget to append *&lt;Maven Installation dir>/bin* your **PATH** environment variable.  

## Wildfly 10 or JBoss EAP 7

Wildfly 10 is a Java EE 7 compatible container, and ship with the latest JBoss open source technologies.

Download a copy of Wildfly from [Wildfly website](httpw://www.wildfly.org), at the moment the latest version is 10.0.0.Final.

Extract the files into your local syste.

Setup *JBOSS_HOME* environment variable, the location points to the Wildfly root folder.

JBoss EAP is the commercial version of Wildfly, it is highly recommended to use in produciton environment, and you can get Redhat professional service if you bought it. Redhat have just released the newest JBoss EAP 7 in the 2016 DevNation conference.

JBoss EAP can be used for development purpose under Redhat Developer Program, after a simple registration in redhat.com, you can download a copy from [https://developers.redhat.com](https://developers.redhat.com) without any cost for study purpose.

## JBoss Developer Studio

Most of the time, I used Maven as build tools, so there is no specific requirements for the development tools. But JBoss Developer Studio is highly recommended, it integreats many JBoss features and eases the Java EE development.

JBoss Developer Studio is a Java EE integrated development environment based on Eclipse. You can install the produciton ready JBoss Developer Studio direclty or install JBoss tools plugin into your existing Eclipse IDE.

1. You can download a copy of JBoss Developer Studio from [JBoss.org](http://jboss.org), at the moment I am writing this post, the latest version is 10.0.0.GA. 

	Install the jar via `java -jar` command.

		java -jar jdevstudio-xxx.jar
		
	It will start the Installer which will guide you to install the JBoss Developer Studio into your local system step by step.

2. Or install the **JBoss Tools** from Eclipse Market if you want to install from a Eclipse IDE.

	1. Download a copy of **Eclipse Java EE Bundle** from [eclipse.org](http://eclipse.org), then extract the files into your local system.
	2. Start **Eclipse IDE**.
	3. Open **Eclipse Market** from **Help** menu.
	4. Search **JBoss Tools** and click **install** button to install it into your Eclipse IDE.

Both way you will get the JBoss development tools installed.  I assume you have already installed the JBoss tools, and I will motion it as **Eclipse** in the further posts, either you are using JBoss Developer Studio or you are using a Eclipse+JBoss Tools plugin.

