# Create a Restful application with AngularJS and Java EE 7

I have created several sample applications to demonstrate different backend solutions for producing REST API. 

In this post, I will create the REST API using JAXRS which is part of Java EE platform. On different application servers, the JAXRS implementation is different. Jersey is the official reference implementation which is shipped with [Glassfish](http://glassfish.java.net) by default, and Resteasy is the JBoss alternative JAXRS implementation on [JBoss platform](http://www.jboss.org)(Jboss AS has been named to [Wildfly](http://www.wildfly.org)). 

## REST API design and implementation

REST API design should embrace the HTTP verbs, for example.

<table>
	<tr>
		<th>URI</th>
		<th>HTTP METHOD</th>
		<th>REQUEST</th>
		<th>RESPONSE/HTTP STATUS</th>
		<th>DESCRIPTION</th>
	</tr>
	<tr>
		<td>/posts</td>
		<td>GET</td>
		<td></td>
		<td>200, [{'id':1, 'title':'my first post'}, {}]</td>
		<td>Get all posts</td>
	</tr>
	<tr>
		<td>/posts</td>
		<td>POST</td>
		<td>{ 'title':'my first post'}</td>
		<td>201</td>
		<td>Creat a post</td>
	</tr>
	<tr>
		<td>/posts/{id}</td>
		<td>GET</td>
		<td></td>
		<td>200, {'id':1, 'title':'my first post'}</td>
		<td>Get post by id</td>
	</tr>
	<tr>
		<td>/posts/{id}</td>
		<td>PUT</td>
		<td>{ 'title':'my first post'}</td>
		<td>205</td>
		<td>Update the post by id</td>
	</tr>
	<tr>
		<td>/posts/{id}</td>
		<td>DELETE</td>
		<td></td>
		<td>205</td>
		<td>Delete the post by id</td>
	</tr>
</table>

E:\Source\hantsylabs\angularjs-ee7-sample>forge
Using Forge at D:\devtools\forge\bin\..

    _____
   |  ___|__  _ __ __ _  ___
   | |_ / _ \| `__/ _` |/ _ \  \\
   |  _| (_) | | | (_| |  __/  //
   |_|  \___/|_|  \__, |\___|
                   |__/

JBoss Forge, version [ 3.0.0.Alpha2 ] - JBoss, by Red Hat, Inc. [ http://forge.jboss.org ]

[angularjs-ee7-sample]$ project-new
***INFO*** Required inputs not satisfied, entering interactive mode
[angularjs-ee7-sample]$ project-new --help
***INFO*** Required inputs not satisfied, entering interactive mode
[angularjs-ee7-sample]$ project-new -h
***INFO*** Required inputs not satisfied, entering interactive mode
* Project name:  angularjs-ee7-sample
? Top level package [org.angularjs.ee7.sample]:  com.hantsylags.angularjs.ee7.sample
? Version [1.0.0-SNAPSHOT]:
? Final name:  angularjs-ee7-sample
? Project location [E:\Source\hantsylabs\angularjs-ee7-sample]:

[0] (x) war
[1] ( ) jar
[2] ( ) parent
[3] ( ) addon
[4] ( ) resource-jar
[5] ( ) ear
[6] ( ) from-archetype

Press <ENTER> to confirm, or <CTRL>+C to cancel.
* Project type: [0-6]

[0] (x) Maven

Press <ENTER> to confirm, or <CTRL>+C to cancel.
* Build system: [0]
-***SUCCESS*** Project named 'angularjs-ee7-sample' has been created.
[angularjs-ee7-sample]$





















































































































































































