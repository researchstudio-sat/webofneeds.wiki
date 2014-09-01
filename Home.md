**Welcome to the webofneeds wiki!**

### Installation
* [Installation Instruction for setting up the node and owner web applications](wiki/setting-up-the-web-apps)<br>
* [Matching service](wiki/matching-service)

If you are having problems have a look at [Troubleshooting](wiki/Troubleshooting).

### Setting up Frontend Development Environment for Windows (AngularJS)
For AngularJS development we need to install Bower.(http://bower.io/)<br>
Bower is a package manager for the web.<br>
Before installing Bower, we have to make sure that we have NodeJS and Git installed.<br>
1. Goto http://nodejs.org/download/ and download the NodeJS version you need.<br>
2. install NodeJS<br>
3. make sure that NodeJS is correctly installed by opening a Windows Command Console and typing `node -v` then enter.<br>
4. install bower by following the instruction here http://bower.io/<br>
4.1. Windows users need to install msygit(https://code.google.com/p/msysgit/) with the right option. see the bower installation instruction for the right option.<br>
5. now bower packages can be installed with the following command: (make sure you've opened the command console in admin mode)<br>
`bower install \<package>#\<version>` <br> 
The package will be installed in the directory `bower_components` which will be created as a sub directory of your actual working directory (if not already existing).
For example, installing angularJS of version 1.0.8 would look like this:<br>
`bower install angular#1.0.8`<br>

### Development Guidelines
* [Building with maven](wiki/Building-with-Maven)
* [Logging](wiki/Logging)