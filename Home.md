### Installation

1. [Building with Maven](wiki/Building-with-Maven)
1. [Setting up the Crypto](wiki/Cryptographic-Keys-and-Certificates)
1. [Installation Instruction for setting up the node web application](wiki/setting-up-the-web-apps)
1. [Setting up the owner web application](wiki/Setting-up-Frontend-Development-Environment)
1. [Matching service](wiki/matching-service)

If you are having problems have a look at [Troubleshooting](wiki/Troubleshooting).

### Setting up Frontend Development Environment for Windows (AngularJS)

1. Goto <http://nodejs.org/download/> and download the NodeJS version you need.<br>
2. install NodeJS<br>
3. make sure that NodeJS is correctly installed by opening a Windows Command Console and typing `node -v` then enter. If it didn't work, check whether or not your node-directory are in your system-path-variable<br>
4. Windows users need to install msygit(http://msysgit.github.io/) with the right option. see the bower installation instruction for the right option.<br>
5. the maven install task will download and install bower and jspm for you that in turn will be used to install the owner-apps dependencies. However maven isn't yet configured to run `jspm install` as there's no easy integration via maven-frontend as with npm. 

Tip: if you get the error "err Registry bower not found", you need to execute the following two commands:
```
npm install -g jspm-bower-endpoint
jspm registry create bower jspm-bower-endpoint
```

Tip: if the owner webapp is missing a lot of js files (look into the browser's js console and network tools), jspm didn't download the js dependencies.
Go to `webofneeds/webofneeds/won-owner-webapp/src/main/webapp` and run `node_modules/jspm/jspm.js install`

### Setting up Build Environment in Jenkins

Install the following programs:<br>
1) jenkins (with plugins: git)<br>
2) maven 3.3.3<br>
3) jdk 8<br>
4) git<br>

For frontend build install:<br>
5) npm<br>
6) nodejs<br>

Execute the following commands:<br>
7) `sudo npm install jspm -g`<br>
8) `sudo npm install -g bower`<br>
9) `sudo npm install -g jspm-bower-endpoint`<br>
10) run the following command as a prebuild jenkins step: `jspm registry create bower jspm-bower-endpoint`<br>

Note: our jenkins jobs are executed in folder: `/var/lib/jenkins/jobs/...`

### Development Guidelines
* [Building with maven](wiki/Building-with-Maven)
* [Logging](wiki/Logging)

<!--
### Building with IntelliJ

1. Conf-Folder
    1. Copy the `conf` folder to `conf.local`
    1. Adapt the properties files to your setup
1. Make sure you have the following external dependencies installed:
    * Maven 3.0.5 (+configured in your IntelliJ). 
    * Tomcat 7.0.57 (+configured in your IntelliJ). 
    * For the owner-app (a more detailed guide can be found [here](https://www.jetbrains.com/idea/help/using-gulp-task-runner.html#d588211e148))
        * Node.js (should be in your $PATH)[2]
        * Bower (should be in your $PATH)[2]
        * Git (should be in your $PATH)
        * Gulp (should be in your $PATH)[2]
        * Nodejs-plugin for IntelliJ 
1. Import into IntelliJ via the Maven task
1. Create Gulp-configuration according to: <https://www.jetbrains.com/idea/help/using-gulp-task-runner.html#d588211e148>, pointing to the owner-app's gulpfile.js [1]
1. Create tomcat-configurations, e.g.:
    * After-launch: `http://localhost:8080/won/`
    * VM-Options: `-XX:MaxPermSize=250m -Dlogback.configurationFile=C:\WoN\webofneeds\webofneeds\conf.local\logback.xml -DWON_CONFIG_DIR=C:\WoN\webofneeds\webofneeds\conf.local -Dsolr.solr.home=C:\WoN\webofneeds\webofneeds\won-matcher-solr\target\won-matcher-solr-0.1-SNAPSHOT\siren\solr`
    * HTTP port: 8080
    * JMX port: 1099
    * Deployment
        * `won-node-webapp:war exploded` as `/won`
        * `won-owner-webapp:war exploded` as `/owner`
        * `apache-solr-3.5.0.war` as `/siren`
1. Make your tomcat deploy-configuration depend on the gulp configuration (don't forget to insert it *before* the packing of the `.war`-files) [1]

[1]: If you don't want to develop at the SCSS, you can skip these steps. Maven install will run gulp. If you do want to develop at the SCSS: Sadly there doesn't seem to be a way to run the gulp configuration when just reloading resources. During development you either need to run gulp manually (there's a handy `watch`-task in gulp) or restart the server every time to see the changes in the scss.

[2]: Should be automatically installed during maven-install thanks to the [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin)

A **major build speedup** can be achieved by running the maven install task with the `copy-*-dependencies` options enabled and then copying the war files from the most generic `target`-folder to `$TOMCAT/shared/lib` and afterwards always using the `skip-dependencies` option for maven install.
-->