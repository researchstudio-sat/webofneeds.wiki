There are several profiles available for building in Maven:
* default
* copy-module-dependencies
* copy-project-dependencies
* skip-dependencies
* lan
* localhost
* forServer
* no-warn
* run-tests
* skip-tests-localhost

## `default`
This is the main profile that is always included. Nothing special here.

## Dependencies
Building the webapps can take a very long time because of a large number of dependencies that have to be copied to the `lib` folder each time. For this reason we created the `copy-module-dependencies`, `copy-project-dependencies` and `skip-dependencies` profiles that only affect the packaging of `won-owner-webapp` and `won-owner-webapp` modules. If these profiles are not selected, the war files are packaged as expected.

Our suggestion is:
* use the `copy-project-dependencies` profile the first time
* copy the dependencies to Tomcat's shared library directory (see Tomcat [documentation](http://tomcat.apache.org/tomcat-6.0-doc/appdev/deployment.html#Shared_Library_Files)) 
* and then every subsequent time you can use the `skip-dependencies` profile and deploy the webapp package without the dependencies.

### `copy-module-dependencies`
This profile marks all dependencies in `won-owner-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. Instead it utilizes the maven plugin `maven-dependency-plugin` and copies the dependencies into a `copiedDependencies` folder inside the project build directory. The contents of this folder can then be copied to Tomcat's shared libraries folder. This way you can avoid always copying the same dependencies when deploying your webapp.

### `copy-project-dependencies`
This profile marks all dependencies in `won-owner-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. Instead it utilizes the maven plugin `maven-dependency-plugin` and copies the dependencies into a `<projectRoot>/target/copiedDependencies` folder. The contents of this folder can then be copied to Tomcat's shared libraries folder. This is useful when both the node and the owner are deployed on the same machine because most (more then half) of the dependencies are shared and it reduces the size significantly.

### `skip-dependencies`
This profile marks all dependencies in `won-owner-webapp` and `won-owner-webapp` modules as `provided` which causes the dependencies not to be included in the packaged file. This causes the copying of dependencies to be skipped and the war file only includes the compiled classes and other resources. This profile is useful when the needed dependencies are already copied into Tomcat's shared library folder and you just want to deploy a new version of your webapp.

## Server

### `lan`

### `localhost`

### `forServer`

## `no-warn`

## Tests

### `run-tests`

### `skip-tests-localhost`
