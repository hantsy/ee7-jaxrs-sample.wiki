# Create a Java EE 7 project from JBoss Developer Studio 9

Create a new project from IDE is more easy.

## Create the porject from IDE templates

Follow the below steps to create the project skeleton.

1. Start IDE. 
2. Open **JBoss Central** dashboard. If it is the first time you are using this IDE, the dashboard should be opned by default.
3. Click **AngularJS Forge** and open the project creation wizard.

      ![AngularJSForge](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-1.png)
	  
4. In the **New Project Example** window, choose a **Target Runtime**, I am using Wildfly 8.2.1.Final in this porject. Then click the **Next** button.

      ![step2](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-2.png)
	  
5. In the next window, input the project name and base package name. Click **Finish** to complete the project creation.

      ![step3](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-3.png)

6. Wait for seconds, the IDE will generate the project skeleton and import it into IDE by you.

   The IDE will open a dialog and allow you to choose if open the cheatsheet of this project. The cheatsheet itself is a step-by-step inactive tutorial to guide you building a Restful application using JAXRS as backend and AngularJS as frontend UI.
   
   Try to follow the cheatsheet to generate your first Restful service and AngularJS based frontend UI.
   
Congratulations! You have created a Restful application successfully.

## Create your first entity

When the IDE is opened, and the created project is selected. Press **Ctrl+4** to trigger the **Forge UI**.

![forge-ui](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-forge.png)

Input **new entity** in the search box to filter the options.

Select **JPA: New Entity**, it will open a dialog to create an entity.

![forge-ui-entity](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-forge-entity.png)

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

   Right click the Editor whitespace and select **Source**, and select **Generate setters and getters** to generate set and get methods for the new added fields of `Post`.
   
2. There is a **Forge Console** view shipped with IDE, open it and change to the project folder. Now you can use the forge command on the project directly, as the ones we have used in the last post.


The next step is generating the Jaxrs related codes.

Press **Ctrl+4**, search **generate** in the filter box, select **REST: Generate Endpoints from Entities**.

![forge-ui-generate](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-forge-generate.png)

Click the checkbox beside the `Post` class we have created, and click **Finish** button to generate the codes.

There is a **Generator** option in the **REST: Generate Endpoints from Entities** dialog. 

* Expose JPA entities directly in the REST resources
* Expose DTOs for JPA entities in the REST resoruces

I would like the second option. DTO is a general design pattern in Java EE world, which behaves as an immutable view in the presentation tier. It is more flexible in future.

Next is generating the AngularJS UI for Post resoruces.

Press **Ctrl+4**, search **scaffold** in the filter box, select **Scaffold: Generate**.

![forge-generate-ui](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-forge-generate-ui.png)

Select **AngularJS** as scaffold type.

![forge-generate-ui2](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-forge-generate-ui2.png)

Select the Post resources to generate UI based on AngularJS.


## Run the project

Open the JBoss developer studio, and import the project into your workspace.

1. Right click the project node.
2. Select **Run AS...** in the context menu.
3. In the run configuration dialog, select the target runtime to run this project. 
   
   Choose the configured the JBoss EAP or Wildfly.

After it is running, open browser and navigate [http://localhost:8080/angularjs-ee7-sample](http://localhost:8080/angularjs-ee7-sample).

![forge.png](https://github.com/hantsy/angularjs-ee7-sample/wiki/ide-run.png)

