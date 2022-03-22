- [Get Reactome Graph database as described here.](https://reactome.org/dev/graph-database)

  Suggest using [Neo4j Desktop](https://reactome.org/dev/graph-database/neo4j-desktop) instead of the manual installation.

An example of manual installation could follow these steps:

- Install Neo4j Community Server following the [instructions](https://neo4j.com/docs/operations-manual/current/installation/).

  - From the Current Releases select **Community Server**.
  - Download [Neo4j Community Edition](https://neo4j.com/download-center/#community)
  - Extract to the desired location, for example: _C:\Program Files\\_
  - This directory will be the Neo4j home, i.e. _C:\Program Files\neo4j-community-4.4.4\\_

- [Download Reactome Graph database](https://reactome.org/download/current/reactome.graphdb.tgz) from downloads [page](https://reactome.org/download-data).

- Extract the compressed _reactome.graphdb.tgz_ graph database file to the databases directory in the Neo4j home:
  i.e. _C:\Program Files\neo4j-community-4.4.4\data\databases\\_ If the file is doubly compressed, decompress also the file _reactome.graphdb.tar_ to the same directory to finally obtain a folder called _graph.db_. It should contain the ".db" files with the database content.

- Rename the folder _graph.db_ to the desired name according to the version: i.e. _reactome.graph.db.v79_. The resulting directory structure should look like: _C:\Program Files\neo4j-community-4.4.4\data\databases\reactome.graph.db.v79\\_

- Modify the Neo4j configuration file "C:\Program Files\neo4j-community-4.4.4\conf\neo4j.conf":

  - For easy access to the data, disable the authentication by uncommenting the line:

  ```
  #dbms.security.auth_enabled=false
  ```

  Remove the '#' character at the beginning of the line:

  ```
  dbms.security.auth_enabled=false
  ```

  - In a simmilar way, allow Neo4j to upgrade the database if needed:

  ```
  #dbms.allow_upgrade=true --> dbms.allow_upgrade=true
  ```

  - Finally, set the correct name of the database for the default. Uncomment the _dbms.default_database_ line and replace with the name of the directory of the database downloaded from Reactome:

  ```
  #dbms.default_database=neo4j --> dbms.active_database=reactome.graph.db.v79
  ```

## Run the Neo4j Browser

- From a command window located at: "C:\Program Files\neo4j-community-4.4.4\bin", run the command:
  ```
  neo4j console
  ```
- Open a browser at [http://localhost:7474/](http://localhost:7474/)

* It may be necessary to install Java 11 to run Neo4j. It can be downloaded [here](https://www.oracle.com/java/technologies/downloads/#java11-windows).
