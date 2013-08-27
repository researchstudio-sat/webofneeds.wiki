## Matching Service

##### prerequesites
[siren](http://siren.sindice.com/)   
[solr](http://lucene.apache.org/solr/) (we use solr coming with siren)  
[ldspider](https://code.google.com/p/ldspider/) (for an easy start we build ldspider with all dependencies and all the other issues for you, take the one in the folder ldspider)  

#### lets go

Let's start with SIREn. SIREn was developed in order to improve pushing Linked Data into
Solr. For detailed information about SIREn please  
have a look at: http://siren.sindice.com/  

We've prepared a siren/solr application that contains our specific configuration. It can be found in the project folder under webofneeds/won-matcher-solr. 

In that folder, type `mvn install`

This builds our code and assembles the web application. It's not a good idea to pack it as a war file and deploy it in tomcat becaus it also contains a 'data' folder which holds the index and which would be deleted upon re-deploying. Rather, tomcat should be configured to load a servlet context from the folder that is created by maven (or rather, a copy of it in a suitable place).

Create a file `[Catalina-conf]/Catalina/localhost/siren.xml` with the following content:
 <Context docBase="/your/path/to/siren/apache-solr-3.5.0.war" debug="0" crossContext="true" >
    <Environment name="solr/home" type="java.lang.String" value="/your/path/to/siren/solr" override="true" />
 </Context>


	
And last, we run ldspider.  
The idea is that ldspider crawls and crawls the won-nodes and feeds siren/solr with  
the Information found on these servers. Siren matches the needs and sends 'hint' messages to the won nodes.

The project folder `webofneeds/ldspider-scripts` contains a list of shellscripts you can use to run ldspider.



For more information on how to use ldspider on the command line, see:
https://code.google.com/p/ldspider/wiki/GettingStartedCommandLine
	
