**prerequesites for won-node and won-owner**:

	jdk 1.6 or later
	tomcat 6 or later
	maven 3
	postgresql 9
	git 

set JAVA_HOME and append maven to the PATH 

installation steps:

clone webofneeds:
	git clone https://github.com/researchstudio-sat/webofneeds.git

and then fetch branch information:

	git fetch origin

and change to branch devel:

	git checkout devel

to get a well functioning database connection copy the file 

	needserver.properties
	
from directory 

	webofneeds/won-node/src/main/resources.localhost/
	
 to 
 
	webofneeds/won-node/src/main/resources.lan/

Enter your database properties and if necessary the hostname there.  
Untill now we've only used a postgresql database.  
But we are confident that mysql or any other relational database will also work.

Replace <localhost> with the name of the computer, where your  
won-node is running:
    
        uri.prefix=http://<localhost>:8080/won


SQL db configuration:

	db.sql.jdbcDriverClass=org.postgresql.Driver
	db.sql.jdbcUrl=jdbc:postgresql://localhost/NeedDataBase
	db.sql.user=test
	db.sql.password=test



**do the same with won-owner**  
copy:

	owner.properties

from:

	webofneeds/won-owner/src/main/resources.localhost
	
to:

	webofneeds/won-owner/src/main/resources.lan

and set DB-Connection-Properties and Hostname as in
needserver.properties above.

Now it is time to build this sweety.  
Go to the root directory and  
check if there is a pom.xml.  
If so, type: 

	$ mvn install -P lan
	
Be patient, it will take one or two minutes.  
After the build-process terminated successful,  
it is time to deploy the war files:

	$ cd webofneeds/won-node-webapp/target
	won.war
	
deploy won.war to a running tomcat instance
and point your browser to:

	http://<hostname>:8080/won

do the same with the won-owner:

	$ cd webofneeds/won-owner-webapp/target
	owner.war -> tomcat

	http://<hostname>:8080/owner

**** congratulation!!
 now you have both running, a won-node and a won-owner****

