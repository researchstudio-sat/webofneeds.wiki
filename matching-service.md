*********************************************************************
***********              matching service         *******************
*********************************************************************

## Matching Service

##### prerequesites
[siren](http://siren.sindice.com/)  
[triplestore(virtuoso)](http://virtuoso.openlinksw.com/) (for now there is no need for a triplestore, but we will use it later)  
[solr](http://lucene.apache.org/solr/) (we use solr coming with siren)  
[ldspider](https://code.google.com/p/ldspider/) (for an easy start we build ldspider with all dependencies and all the other issues for you, take the one in the folder ldspider)  

#### lets go

Let's start with SIREn. SIREn was made for better pushing Linked Data into 
Solr. For detailed information about SIREn please 
have a look at: http://siren.sindice.com/
First and foremost you have to clone SIREn from github:

	git clone git://github.com/rdelbru/SIREn.git

With it you have the master branch. But the current up-to-date 
branch is wip-0.2.3, there is a fixed dependency what 
have not been merged in the master branch yet. 
However, get that shit now: 

	git fetch origin
	git checkout wip-0.2.3

Now go to folder SIREn/siren-solr/

	cd SIREn/siren-solr
	
And add a new directory called webofneeds there:

	mkdir webofneeds

If you done all alright, you might find the following path:

	SIREn/siren-solr/webofneeds
	
For a short time we change to our recently build 
webofneeds-repository:

	cd webofneeds/webofneeds/won-matcher-solr
	
and build a jar-file:

	mvn assembly:assembly -DdescriptorId=jar-with-dependencies

This we copy from directory /target to the above-created directory:

	cp target/solr-jar-with-dependencies.jar SIREn/siren-solr/webofneeds/
	
We have to do a configuration entry in siren/solr:

	cd SIREn/siren-solr/example/solr/conf
	
there we edit the file:
	
	solrconfig.xml
	
and add the following code-snippet in the space of <config> ... </config> tags:

	<requestHandler name="mlt" class="solr.MoreLikeThisHandler" />
	<lib dir="../../webofneeds" regex=".*\.jar" />
	<updateHandler class="solr.DirectUpdateHandler2">
		<listener event="postCommit" class="won.matcher.solr.UpdateListener" />
	</updateHandler>
	
And last, we run ldspider.
The thought is, ldspider crawls and crawls the won-nodes and feeds siren/solr with
the Information found on these servers.
On commandline type:

	java -jar ldspider-trunk.jar -c 10 -s seed.txt -osi http://localhost:8080/siren -f http://www.w3.org/2000/01/rdf-schema#member -f http://www.webofneeds.org/model/belongsToNeed -f http://www.webofneeds.org/model/remoteConnection -f http://www.webofneeds.org/model/remoteNeed -f http://www.webofneeds.org/model/hasConnections

A further list of options you find at the usage:
https://code.google.com/p/ldspider/wiki/GettingStartedCommandLine
	
