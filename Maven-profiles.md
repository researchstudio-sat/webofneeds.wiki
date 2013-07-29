There are several profiles available for building in Maven:
* default
* copy-module-dependencies
* copy-project-dependencies
* skip-dependencies
* localhost
* no-warn
* run-tests
* skip-tests-localhost

## `default`
This is the main profile that is always included. Nothing special here.

## Dependencies
Building the webapps can take a very long time because of a large number of dependencies that have to be copied to the `lib` folder each time. For this reason we created the `copy-module-dependencies`, `copy-project-dependencies` and `skip-dependencies` profiles that only affect the packaging of `won-node-webapp` and `won-owner-webapp` modules. If these profiles are not selected, the war files are packaged as expected.

Our suggestion is:
* use the `copy-project-dependencies` profile the first time
* copy the dependencies to Tomcat's shared library directory (see Tomcat [documentation](http://tomcat.apache.org/tomcat-6.0-doc/appdev/deployment.html#Shared_Library_Files)) 
* and then every subsequent time you can use the `skip-dependencies` profile and deploy the webapp package without the dependencies. This way, the webapps pull in the required project jars (won-*.jar) from your local repository. This means that those have to be rebuilt if they change.

### `copy-module-dependencies`
This profile marks all dependencies in `won-node-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. Instead it utilizes the maven plugin `maven-dependency-plugin` and copies the dependencies into a `copiedDependencies` folder inside the project build directory. The contents of this folder can then be copied to Tomcat's shared libraries folder. This way you can avoid always copying the same dependencies when deploying your webapp.

### `copy-project-dependencies`
This profile marks all dependencies in `won-owner-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. Instead it utilizes the maven plugin `maven-dependency-plugin` and copies the dependencies into a `<projectRoot>/target/copiedDependencies` folder. The contents of this folder can then be copied to Tomcat's shared libraries folder. This is useful when both the node and the owner are deployed on the same machine because most (more then half) of the dependencies are shared and it reduces the size significantly.

### `skip-dependencies`
This profile marks all dependencies in `won-owner-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. This causes the copying of dependencies to be skipped and the war file only includes the compiled classes and other resources. This profile is useful when the needed dependencies are already copied into Tomcat's shared library folder and you just want to deploy a new version of your webapp.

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

Second, you will need to copy the `.properties` files found at [/won-node-webapp/src/main/resources] (https://github.com/researchstudio-sat/webofneeds/tree/master/webofneeds/won-node-webapp/src/main/resources) and [/won-owner-webapp/src/main/resources] (https://github.com/researchstudio-sat/webofneeds/tree/master/webofneeds/won-owner-webapp/src/main/resources) to corresponding directories in the `{path-to-deployment-profiles-dir}` directory and adapt them to your server. This mainly comes down to changing the server host name unless you wish to configure database and other properties.

Third, you will need to set up a tomcat user and give him `manager-script` permission. For details please check the Tomcat 7 documentation and [cargo Tomcat 7 documentation](http://cargo.codehaus.org/Tomcat+7.x)

Now you can deploy your webapps with just one command: `mvn clean integration-test -P skip-dependencies,server.serverName`

### `localhost`

Builds `won-node-webapp` and `won-owner-webapp` for deployment on your local machine.

## `no-warn`

## Tests

### `run-tests`

### `skip-tests-localhost`
