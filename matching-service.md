##### prerequesites
[siren](http://siren.sindice.com/)  
[triplestore(virtuoso)](http://virtuoso.openlinksw.com/) (for now there is no need for a triplestore, but we will use it later)  
[solr](http://lucene.apache.org/solr/) (we use solr coming with siren)  
[ldspider](https://code.google.com/p/ldspider/) (for now we build a ldspider with all dependencies and other issues for you, take the one, which you can find in the folder ldspider)  

###### lets go

# build siren (see github)

	git clone git://github.com/rdelbru/SIREn.git
	
get the latest branch (wip-0.2.3):
	
	git fetch origin
	git checkout wip-0.2.3

# add folder /webofneeds to SIREn/siren-solr/


	/*
	*	
	*	zu klärende frage: wo wird wann siren zu webofneeds hinzugefügt 
	*	
	*/

# go to webofneeds/webofneeds/won-matchr-solr
# and build 
	cd won-siren-solr
	mvn assembly:assembly -DdescriptorId=jar-with-dependencies
	cp target/solr-jar-with-dependencies.jar to [siren-dir]/siren-solr/webofneeds/

# add configuration entry to siren/solr:
	cd [siren-dir]/siren-solr/example/solr/conf
# edit solrconfig.xml - add this snippet inside the <config> ... </config> element:

	<requestHandler name="mlt" class="solr.MoreLikeThisHandler" />
	<lib dir="../../webofneeds" regex=".*\.jar" />
	<updateHandler class="solr.DirectUpdateHandler2">
		<listener event="postCommit" class="won.matcher.solr.UpdateListener" />
	</updateHandler>

# and now it is time to run ldspider
# go to directory webofneeds/ldspider
# and check if there is ldspider-trunk.jar
# if so, type:

java -jar ldspider-trunk.jar -c 10 -s seed.txt -osi http://sat001:8080/siren -f http://www.w3.org/2000/01/rdf-schema#member -f http://www.webofneeds.org/model/belongsToNeed -f http://www.webofneeds.org/model/remoteConnection -f http://www.webofneeds.org/model/remoteNeed -f http://www.webofneeds.org/model/hasConnections
	
