## Timetable
Timetable system in GMIT is used to utilise and organise rooms usage. These are being mainly used for lectures and practical classes, exams but can be used for other purposes, like meetings or tutorials.  

Rooms are divided by capacity and specialised equipment, like a computer, chemical laboratories.
Students are attending programmes which are housed by their respected departments. Each program has modules and each module has defined the number of hours. These hours can be divided into lectures and practical hours depending on a module. Practical hours usually require specialised room.  

Students participate in a program and are divided into designated groups. Each group of students has separate practical classes.

Staff usually lecture the lectures and/or lead the practical classes. Different staff can participate in one or many modules and different modules can have one or many staff.

The timetable is generated at the beginning of each semester and mostly remain unchanged throughout its duration. Staff and students frequently use this system throughout of semester to find where and when are an activity they participating in is conducted.  

## Relational and Graph databases
Relational databases store highly structured data in tables with predetermined columns of certain types and many rows of the same type of information. Different data is stored in different tables and searching through data usually requires to JOIN the tables via primary to a foreign-key combination. This is taxing on resources as whole tables have to be loaded. Complex searching through multiple tables can cause performance issues. 

Graph databases have better support for a connection between data (relationships), or those implicit connections indicated via foreign-keys in the traditional relational databases. Each node in the graph database model contains a list of relationship records that represent its relationships to other nodes. These relationship records are organized by type and direction and may hold additional attributes. Whenever you run the equivalent of a JOIN operation, the database just uses this list and has direct access to the connected nodes, eliminating the need for an expensive computation.  

In a graph database, each record has to be examined individually during a query in order to determine the structure of the data, on the other hand, relational databases, use less storage space because they don't have to store all the relationships at the individual record level. This means that graph databases are well-suited to irregular, complex structures.

To Sum it up, the key difference between a graph and relational database is that relational databases work with sets while graph databases work with paths. Graph databases are much faster than relational databases for connected data. A consequence of this is that query latency in a graph database is proportional to how much of the graph you choose to explore in a query, and is not proportional to the amount of data stored.  

## Neo4j
Neo4j is a graph database management system developed by Neo Technology, Inc. Described by its developers as an ACID-compliant[1] transactional database with native graph storage and processing, Neo4j is the most popular graph database according to db-engines.com.[2] Neo4j is available in a GPL3-licensed[3] open-source "community edition". The data structure in Neo4j is as everything is stored in the form of either an edge, a node, or an attribute. Each node and edge can have any number of attributes. Both the nodes and edges can be labelled. Labels can be used to narrow searches. As of version 2.0, indexing was added to Cypher with the introduction of schemas.  

## References
[1] Atomicity Consistency Isolation Durability (ACID) is a concept referring to a database system’s four transaction properties: atomicity, consistency, isolation, and durability.  
[2] DB-Engines Ranking of Graph DBMS. DB-Engines. February 2016. Retrieved 2016-02-28  
[3] The GNU General Public License (GNU GPL or GPL) is a widely used free software license, which guarantees end users the freedom to run, study, share and modify the software.  