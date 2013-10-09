# Building for the Impatient
## Building slowly but easily
To build the project, go to the webofneeds folder and type

`mvn install`

This will build the whole project and package the webapps. 

WARNING: the artifacts (war files) will be **huge** and take a **long time** to build. See [below](Building-with-Maven#building-quickly-includes-a-manual-configuration-step) for a fix.

## Deploying to tomcat etc
If you've provided all the necessary configuration (see [below](Building-With-Maven#server)), you can deploy the artifacts with the command

`mvn deploy`

## Building quickly (includes a manual configuration step)
As we said above, the war files you get with `mvn install` are huge and the build takes long because of a large number of dependencies that have to be copied to the `lib` folder each time. Here's the fix:
* go to `won-owner-webapp` and do
`mvn clean install -Pcopy-module-dependencies -Pskip-dependencies`
* then to `won-node-webapp` and do
`mvn clean install -Pcopy-module-dependencies -Pskip-dependencies`
* then to `won-matcher-webapp` and do
`mvn clean install -Pcopy-module-dependencies -Pskip-dependencies`


1. All the **dependencies are copied** to `<module-dir>/target/copiedDependencies`
2. The war files are built **without the dependencies** (except for those from within the project)

Now you have to do this:

1. **Copy the dependencies** to your tomcat's **shared libraries folder** (see Tomcat [documentation](http://tomcat.apache.org/tomcat-6.0-doc/appdev/deployment.html#Shared_Library_Files)) 
2. Deploy the war files to the tomcat server (you may use `mvn deploy`)

## Building quickly (after the manual configuration step is done)

`mvn clean install -Pskip-dependencies` or

`mvn clean install deploy -Pskip-dependencies,<serverprofile>` if you want to deploy in one go. Note the section about the server profile [below](Building-With-Maven#server).

# More details
## Maven profiles overview
There are several profiles available for building in Maven:
* `copy-module-dependencies` - copies dependencies to `<module-dir>/target/copiedDependencies` in lifecycle phase `verify`
* `copy-project-dependencies` - copies dependencies to `<exec-dir>/target/copiedDependencies` in lifecycle phase `verify`
* `skip-dependencies` - sets many dependencies' scopes to `provided`. Causes faster builds with smaller war files.
* `localhost` (active by default) - assumes resources in `src/main/resources.localhost`
* `no-warn` - suppresses warnings
* `skip-tests` - skips the tests

## Deployment to Tomcat etc
The modules 
* `won-owner-webapp`
* `won-node-webapp`
* `won-matcher-solr`
are configured to deploy to suitable containers in lifecycle phase `deploy`.

## Server

The `won-owner-webapp` and `won-node-webapp` have plugin configurations that allow you to deploy your app to a Tomcat 7 container using [maven cargo] (http://cargo.codehaus.org/Maven2+plugin). First, you will have to configure a profile (in the main `.pom` file or your settings file located at `{HOME-DIR}/.m2/settings.xml`) that will look like this:

    <profiles>
    ...
    <profile>
    	<id>server.{name}</id>
    	<properties>
    		<server.id>{serverHostName}</server.id>
    		<won.node.properties.dir>{path-to-deployment-profiles-dir}/resources.${server.id}/node</won.node.properties.dir>
    		<won.owner.properties.dir>{path-to-deployment-profiles-dir}/resources.${server.id}/owner</won.owner.properties.dir>
    		<tomcat.url>http://${server.id}:8080/manager/text</tomcat.url>
    		<tomcat.user>{tomcat-user}</tomcat.user>
    		<tomcat.password>{tomcat-password}</tomcat.password>
    	</properties>
    </profile>
    ...
    </profiles>

Second, you will need to copy the `.properties` files found at 
[/won-node-webapp/src/main/resources] (https://github.com/researchstudio-sat/webofneeds/tree/master/webofneeds/won-node-webapp/src/main/resources) 
and 
[/won-owner-webapp/src/main/resources] (https://github.com/researchstudio-sat/webofneeds/tree/master/webofneeds/won-owner-webapp/src/main/resources) 
to corresponding directories in the `{path-to-deployment-profiles-dir}` directory and adapt them to your server. This mainly comes down to changing the server host name unless you wish to configure database and other properties.

Third, you will need to set up a tomcat user and give him `manager-script` permission. For details please check the Tomcat 7 documentation and [cargo Tomcat 7 documentation](http://cargo.codehaus.org/Tomcat+7.x)

Now you can deploy your webapps with just one command: `mvn clean deploy -P skip-dependencies,server.serverName`
