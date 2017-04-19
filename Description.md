## Neo4j
Neo4j is a graph database management system developed by Neo Technology, Inc. Described by its developers as an ACID-compliant[1] transactional database with native graph storage and processing, Neo4j is the most popular graph database according to db-engines.com.[2] Neo4j is available in a GPL3-licensed[3] open-source "community edition". The data structure in Neo4j is as everything is stored in the form of either an edge, a node, or an attribute. Each node and edge can have any number of attributes. Both the nodes and edges can be labelled. Labels can be used to narrow searches. As of version 2.0, indexing was added to Cypher with the introduction of schemas.[4]

## Timetable
Room, Student, Lecturer structure. Challenges described.

## Comparison between Relational and Graph database
Relational databases store highly structured data in tables with predetermined columns of certain types and many rows of the same type of information, and, thanks in part to the rigidity of their organisation, require developers and applications to strictly structure the data used in their applications.

In some regards, graph databases are like the next generation of relational databases, but with better support for a connection between data (relationships), or those implicit connections indicated via foreign-keys in the traditional relational databases. Each node in the graph database model directly and physically contains a list of relationship records that represent its relationships to other nodes. These relationship records are organised by type and direction and may hold additional attributes. Whenever you run the equivalent of a JOIN operation, the database just uses this list and has direct access to the connected nodes, eliminating the need for an expensive search/match computation.  

This ability of pre-materializing relationships into database structures allows the graph databases to provide performances of several orders of magnitude, especially for join heavy queries. The resulting data models are much simpler and at the same time more expressive than those produced using traditional relational.[5]

## References
[1] Atomicity Consistency Isolation Durability (ACID) is a concept referring to a database system’s four transaction properties: atomicity, consistency, isolation, and durability.
[2] DB-Engines Ranking of Graph DBMS. DB-Engines. February 2016. Retrieved 2016-02-28
[3] The GNU General Public License (GNU GPL or GPL) is a widely used free software license, which guarantees end users the freedom to run, study, share and modify the software.
[4] The Neo4j Manual v2.1.5.
[5] https://neo4j.com/developer/graph-db-vs-rdbms/