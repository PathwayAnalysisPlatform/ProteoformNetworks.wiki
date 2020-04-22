* Install Neo4j Community Server following the [instructions](https://neo4j.com/docs/operations-manual/current/installation/).
  * From the Current Releases select "Community Server".
  * Download [Neo4j Community Edition](https://neo4j.com/download-center/#community) 
  * Extract to a location that does not require super user permissions, such as "C:\Users\username\\"
  * This directory will be the Neo4j home, i.e. "C:\Users\username\neo4j-community-4.0.3\\"

* Download Reactome Graph database from [downloads page](https://reactome.org/download-data).

* Extract the compressed *reactome.graphdb.tgz* graph database file to the databases directory in the Neo4j home:
i.e. "C:\Users\username\neo4j-community-4.0.3\data\databases\\"
* If the file is doubly compressed, extract also the file *reactome.graphdb.tar* to the same directory to finally obtain a folder with the uncompressed database files, i.e. "reactome.graph.db.v72". The resulting directory structure should look like: "C:\Users\luisp\neo4j-community-4.0.2\data\databases\reactome.graph.db.v72\\"

* Modify the Neo4j configuration file "C:\Users\luisp\neo4j-community-4.0.3\conf\neo4j.conf":
  * For easy access to the data, disable the authentication by uncommenting the line:
  ~~~~
  #dbms.security.auth_enabled=false
  ~~~~

    Remove the '#' character at the beginning of the line:

  ~~~~
  dbms.security.auth_enabled=false
  ~~~~

  * In a simmilar way, allow Neo4j to upgrade the database if needed:
  ~~~~
  #dbms.allow_upgrade=true --> dbms.allow_upgrade=true
  ~~~~

  * Finally, uncomment the active_database line and set as default the database downloaded from Reactome:
  ~~~~
  #dbms.active_database=graph.db --> dbms.active_database=reactome.graph.db.v72
  ~~~~

## Run the Neo4j Browser

  * From a command window located at: "C:\Users\username\neo4j-community-4.0.3\bin", run the command:
    ~~~~ 
    neo4j console
    ~~~~
  * Open a browser at [http://localhost:7474/](http://localhost:7474/)