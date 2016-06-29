# Create a Java EE 7 project by JBoss Forge



JBoss Forge is a scacaold tool for Java EE, it help developers to create a Java EE project in minutes.

## Generate porject skeleton

At the moment I was writing this post the final stable is 2.20.1.Final, and there also is an experimentable version provided for developers.

Download a copy of Forge distribution from [Forge home page](http://forge.jboss.org). 

Extract the files into your local system, and add _ForgeInstallDir\bin_ into your **PATH** environment variable.

Open system terminal and type `forge` command.

<pre>
E:\Source\hantsylabs\angularjs-ee7-sample>forge
Using Forge at D:\devtools\forge\bin\..

    _____
   |  ___|__  _ __ __ _  ___
   | |_ / _ \| `__/ _` |/ _ \  \\
   |  _| (_) | | | (_| |  __/  //
   |_|  \___/|_|  \__, |\___|
                   |__/

JBoss Forge, version [ 3.0.0.Alpha2 ] - JBoss, by Red Hat, Inc. [ http://forge.jboss.org ]

[hantsylabs]$ project-new
***INFO*** Required inputs not satisfied, entering interactive mode
* Project name:  angularjs-ee7-sample
? Top level package [org.angularjs.ee7.sample]:  com.hantsylabs.angularjs.ee7.sample
? Version [1.0.0-SNAPSHOT]:
? Final name:  angularjs-ee7-sample
? Project location [E:\Source\hantsylabs]:
? Overwrite existing project location [y/N]: y

[0] (x) war
[1] ( ) jar
[2] ( ) parent
[3] ( ) addon
[4] ( ) resource-jar
[5] ( ) ear
[6] ( ) from-archetype

Press <ENTER> to confirm, or <CTRL>+C to cancel.
* Project type: [0-6] 0

[0] (x) Maven

Press <ENTER> to confirm, or <CTRL>+C to cancel.
* Build system: [0] 0
\***SUCCESS*** Project named 'angularjs-ee7-sample' has been created.
[angularjs-ee7-sample]$
</pre>

An empty project is generated in the folder _angularjs-ee7-sample_.

## Create your first entity

JBoss Forge provides a serise of commands for Java EE facilities by default, there also a lot of third party addons provided by community, please go to the official [JBoss Forge](http://forge.jboss.org) home page for more details.

Forge provides several `XXX-setup` commands to choose which specifications will be included in the codes. For example, `javaee-setup`, `cdi-setup`, `ejb-setup`, `servlet-setup` etc.

When enter Forge console, press TAB key to get hint any time.

Setup JPA. Choose version `2.1` and database type is `H2`.

    $ jpa-setup --provider Java\ EE --jpa-version 2.1 --container WILDFLY --schema-generation-type DROP_CREATE --db-type H2
	
Create entity Post.

    $ jpa-new-entity --named Post --table-name posts --target-package com.hantsylabs.angularjs.ee7.sample --id-strategy AUTO
	
Add a field `title` to the `Post` entity.
		
    $ jpa-new-field  --named title --target-entity com.hantsylabs.angularjs.ee7.sample.Post --type String --column-name title --not-nullable --length 200

    ***SUCCESS*** Field title created

Add another field `content` to the `Post` entity.

    $ jpa-new-field  --named content --target-entity com.hantsylabs.angularjs.ee7.sample.Post --type String --column-name content --not-nullable

    ***SUCCESS*** Field content created

Add a field `createdOn` to the `Post` entity.

    $ jpa-new-field  --named createdOn --target-entity com.hantsylabs.angularjs.ee7.sample.Post --type java.util.Date --column-name created_on

    ***SUCCESS*** Field createdOn created
	
Setup JAXRS, choose the latest 2.0 version and use a java class to configure Jaxrs.

    $ rest-setup --application-path rest --jaxrs-version 2.0 --target-package  com.hantsylabs.angularjs.ee7.sample.rest --config APP_CLASS
	
Genrate REST API from entities directly.

    $ rest-generate-endpoints-from-entities --targets com.hantsylabs.angularjs.ee7.sample.Post --ejb-version 3.2 --package-name com.hantsylabs.angularjs.ee7.sample.rest --generator ROOT_AND_NESTED_DTO
	
Genrate UI via AngularJS, JBoss Forge provided a AngularJS addon.

    $ scaffold-generate --cdi-version 1.1 --provider AngularJS --targets com.hantsylabs.angularjs.ee7.sample.Post
	
  If you have not installed AngularJS, install it firstly.
    
    $ addon-install-from-git --url https://github.com/forge/angularjs-addon.git

  It will clone the source code of angularjs forge addon from Github, then build it and install it into your local forge addon folder.
  
  
 Build the project.
 
    $ build
	
   It will build the whole project into a war package.
   
## Run the project

Open the JBoss developer studio, and import the project into your workspace.

1. Select **Import...** from **File**.
2. In the **Import** dialog, select **Exsting Maven Project** under **Maven** item.
3. Click **Next** button and select the project location.
4. After the project is imported into the workspace, run it on a JBoss EAP or Wildfly server.

After it is running, open browser and navigate [http://localhost:8080/angularjs-ee7-sample](http://localhost:8080/angularjs-ee7-sample).

![forge.png](https://github.com/hantsy/angularjs-ee7-sample/wiki/forge.png)

## Tips

1. In Forge console, try to hint **TAB** button to get available commands or options of a command. 

2. By default, the generate pom.xml set Java version to 1.7 if you want to use 1.8, adjust it by `project-set-compiler-version` command.

		$ project-set-compiler-version --source-version 1.8 --target-version 1.8

3. On my local system, Forge is really a litle slow. Try increase the memory settings by add a `FORGE_OPTS` enviroment variable.

   	
		set FORGE_OPTS="-Xmx2048m"// Windows 
		export FORGE_OPTS="-Xmx2048m"//Linux
	
	
	
	
	