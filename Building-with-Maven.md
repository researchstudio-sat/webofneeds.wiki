# Building for the Impatient
## Building slowly but easily
To build the project, go to the webofneeds folder and type

`mvn install`

This will build the whole project, including some larger artifacts that you may or may not need. To skip building all of those, use 

`mvn install -P skip-frontend,skip-matcher-uberjar,skip-tests,skip-bot-uberjar,skip-matcher-rescal-uberjar,skip-node-webapp-war,skip-owner-webapp-war`

Details:
* `/webofneeds/won-node-webapp/target/won-node-webapp-[version].war`: the web application for the WoN node (the linked data server and communication node)
  * skip this using the maven profile 'skip-node-webapp-war'
  * skip building the war file and just exploding it in the target folder with the maven profile 'skip-node-webapp-war-but-explode'
* `webofneeds/won-owner-webapp/won-owner-webapp-[version].war`: the user-facing application that talks to WoN nodes in the background
  * skip the complete 'frontend' install and generation (i.e. npm install and resource munging with gulp) before building the webapp with the maven profile 'skip-frontend'
  * skip the 'frontend' install but do generation (i.e. resource munging with gulp) before building the webapp with the maven profile 'skip-frontend-all-but-gulp'
  * skip building the webapp using the maven profile 'skip-owner-webapp-war'
  * skip building the war file and just exploding the webapp in the target folder with the maven profile 'skip-owner-webapp-war-but-explode'
* `/webofneeds/won-bot/target/bots.jar`: a jar file that includes all the necessary dependencies for running some [Bot](https://github.com/researchstudio-sat/webofneeds/blob/master/webofneeds/won-bot/README.md) implementations.
  * skip this using the maven profile 'skip-bot-uberjar'
* `/webofneeds/won-matcher-service/target/won-matcher-service.jar`: a jar file that includes all the necessary dependencies for running the main matching service
  * skip this using the maven profile 'skip-matcher-uberjar'
* `/webofneeds/won-matcher-rescal/target/won-matcher-rescal.jar`: a jar file that includes all the necessary dependencies for running a [RESCAL](https://github.com/nzhiltsov/Ext-RESCAL) based matcher.
  * skip this using the maven profile 'skip-matcher-rescal-uberjar'




WARNING: the artifacts (war files) will be **huge** and may take a **long time** to build, especially if your virus scanner is configured to perform an on-access scan each jar file :). See [below](Building-with-Maven#building-quickly-includes-a-manual-configuration-step) for a fix.

HINT: there may be problems with some maven versions, choose the newest maven version. maven 3.3.3 is working for us 

## Building quickly (includes a manual configuration step)
As we said above, the war files you get with `mvn install` are huge and the build takes long because of a large number of dependencies that have to be copied to the `lib` folder each time. Here's the fix:
* go to the toplevel `webofneeds` folder and do
`mvn clean install -Pcopy-project-dependencies,skip-dependencies` (adding other skip-* profiles of your choice, as explained above)

1. All the **dependencies are copied** to `target/copiedDependencies`
2. The war files are built **without the dependencies** (except for those from within the project)

Now you have to do this:

1. **Copy the dependencies** to your tomcat's **shared libraries folder** (see Tomcat [documentation](http://tomcat.apache.org/tomcat-8.0-doc/appdev/deployment.html#Shared_Library_Files)) 
2. Deploy the war files to the tomcat server

## Building quickly (after the manual configuration step is done)

`mvn clean install -Pskip-dependencies,skip-tests` or

# Other maven profiles
In addition to the profiles mentioned above, there are several profiles available for building in Maven:
* `copy-module-dependencies` - copies dependencies to `<module-dir>/target/copiedDependencies` in lifecycle phase `validate`
* `copy-project-dependencies` - copies dependencies to `<exec-dir>/target/copiedDependencies` in lifecycle phase `validate`
* `skip-dependencies` - sets many dependencies' scopes to `provided`. Causes faster builds with smaller war files.
* `no-warn` - suppresses warnings
* `skip-tests` - skips the tests

### Speeding up server startup
At startup, the jasper compiler seems to scan all jar files that are not explicitly excluded for tag library descriptors. We don't really need this, as we don't use JSPs. Therefore, all our common libs should be excluded from scanning. A list of these files can be found in 
```
/toolconfig/tomcat/tomcat-jasper-scan-exclude-jars.txt
```
Find the `catalina.properties` file for your deployment and add the list to the values for config property

`tomcat.util.scan.DefaultJarScanner.jarsToSkip` 
and
`org.apache.catalina.startup.TldConfig.jarsToSkip`