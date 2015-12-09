# Create a Java EE 7 project from JBoss Developer Studio 9

JBoss Developer Studio is Java EE integrated development environment based on Eclipse. 

## Install JBoss Developer Studio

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

## Create the porject from IDE templates

Follow the below steps to create the project skeleton.

1. Start IDE. 
2. Open **JBoss Central** dashboard. If you are the first time to use IDE, it should open the dashboard by default.
3. Click **AngularJS Forge** and open the project creation wizard.

      ![AngularJSForge](ide-1.png)
	  
4. In the **New Project Example** window, choose a **Target Runtime**, I am using Wildfly 8.2.1.Final in this porject. Then click the **Next** button.

      ![step2](ide-2.png)
	  
5. In the next window, input the project name and base package name. Click **Finish** to complete the project creation.

      ![step3](ide-3.png)

6. Wait for seconds, the IDE will generate the project skeleton and import it into IDE by you.

   The IDE will open a dialog and allow you to choose if open the cheatsheet of this project. The cheatsheet itself is a step-by-step inactive tutorial to guide you building a Restful application using JAXRS as backend and AngularJS as frontend UI.
   
   Try to follow the cheatsheet to generate your first Restful service and AngularJS based frontend UI.
   
Congratulations! You have created a Restful application successfully.

## Create your first entity

When the IDE is opened, and the created project is selected. Press **Ctrl+4** to trigger the **Forge UI**.

![forge-ui](ide-forge.png)

Input **new entity** in the search box to filter the options.

Select **JPA: New Entity**, it will open a dialog to create an entity.

![forge-ui-entity](ide-forge-entity.png)

Input the Entity Name  `Post` and table name `posts`. Click **Finish** button to create the Entity class.

The next step is adding two fields `title` and `content` as last post.

Press **Ctrl+4** again. Open the interactive Forge shell UI and then select **JPA: New Field** to add new fields. 

You can also use the following way to complete the `Post` class.

1. Open `Post` class and add the following content directly.

    @Column(name = "title")
	@NotNull
	private String title;

	@Column(name = "content")
	@NotNull
	private String content;

   Generate setters and getters from IDE directly.
   
2. There is a **Forge Console** view shipped with IDE, open it and change to the project folder. Now you can use the forge command on the project directly, as the ones we have used in the last post.


The next step is generating the Jaxrs related codes.

Press **Ctrl+4**, search **generate** in the filter box, select **REST: Generate Endpoints from Entities**.

![forge-ui-generate](ide-forge-generate.png)

Click the checkbox beside the `Post` class we have created, and click **Finish** button to generate the codes.

There is a **Generator** option in the **REST: Generate Endpoints from Entities** dialog. 

* Expose JPA entities directly in the REST resources
* Expose DTOs for JPA entities in the REST resoruces

I would like the second option. DTO is a general design pattern in Java EE world, which behaves as an immutable view in the presentation tier. It is more flexible in future.

Next is generating the AngularJS UI for Post resoruces.

Press **Ctrl+4**, search **scaffold** in the filter box, select **Scaffold: Generate**.

![forge-generate-ui](ide-forge-generate-ui.png)

Select **AngularJS** as scaffold type.

![forge-generate-ui2](ide-forge-generate-ui2.png)

Select the Post resources to generate UI based on AngularJS.


## Run the project

Open the JBoss developer studio, and import the project into your workspace.

1. Select **Import...** from **File**.
2. In the **Import** dialog, select **Exsting Maven Project** under **Maven** item.
3. Click **Next** button and select the project location.
4. After the project is imported into the workspace, run it on a JBoss EAP or Wildfly server.

After it is running, open browser and navigate [http://localhost:8080/angularjs-ee7-sample](http://localhost:8080/angularjs-ee7-sample).

![forge.png](https://github.com/hantsy/angularjs-ee7-sample/wiki/jdev-run.png)

## Tips

1. In Forge console, try to hint **TAB** button to get available commands or options of a command. 

2. By default, the generate pom.xml set Java version to 1.7 if you want to use 1.8, adjust it by `project-set-compiler-version` command.

		$ project-set-compiler-version --source-version 1.8 --target-version 1.8

3. On my local system, Forge is really a litle slow. Try increase the memory settings by add a `FORGE_OPTS` enviroment variable.

   	
		set FORGE_OPTS="-Xmx2048m"// Windows 
		export FORGE_OPTS="-Xmx2048m"//Linux
	
	
	
	
	