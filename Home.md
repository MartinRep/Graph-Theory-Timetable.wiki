# Welcome to the Graph-Theory-Timetable wiki
***
## Introduction

This repository was created as a part of the Third level education module project. This should prototype
and possibly find a solution for a timetable issues in college like environment.
 
### Requirements
You are required to design and prototype a Neo4j [2] database for use
in a timetabling system for a third level institute like GMIT [1]. The database
should store information about student groups, classrooms, lecturers, and
work hours – just like the currently used timetabling system at GMIT.
The document should clearly state what data needs to be stored by a
timetabling system, and how that data is to be represented in the database.
This means that you must clearly specify the design choices you have made
as to what data are represented as nodes, relationships, labels, relationship
types or properties. It should also specify, and give examples of, Cypher
queries for creating, retrieving, updating and deleting data.
The prototype database must contain data from GMIT’s own timetabling
system, in the structure set out in your design document. The data can be
copied or scraped from GMIT’s timetabling website, or otherwise obtained.
You should include, as a separate section in your design document, how you
obtained the data in your prototype database.

### Neo4j
Neo4j is a graph database management system developed by Neo Technology, Inc. Described by its developers as an ACID-compliant[3] transactional database with native graph storage and processing, Neo4j is the most popular graph database according to db-engines.com.[4] Neo4j is available in a GPL3-licensed[5] open-source "community edition". The data structure in Neo4j is as everything is stored in the form of either an edge, a node, or an attribute. Each node and edge can have any number of attributes. Both the nodes and edges can be labelled. Labels can be used to narrow searches. As of version 2.0, indexing was added to Cypher with the introduction of schemas.[6]

### Timetable
Room, Student, Lecturer structure. Challenges described.

###Compartment between Relational and Graph databases
Why use graph theory to improve the timetable management system.

## Design
Describe in detail function of nodes and relationships in this project. What is gonna be implemented as Node and what as a relationship. 

### Future database expansion
Explain and demonstrate how simple is to expand on DB, just by adding new properties to nodes. New skills of lecturer, new modules for a student.

###Use of Graph database.
!Include advantages for creating a new timetable, only by dropping relations, keeping all nodes.!

## Implementation

### Create database
How to create first nodes and relations between them. Include Cypher queries.

### Student queries
Demonstrate and explain query for individual student timetable.

### Room queries
Demonstrate and explain query for specific room availability.

### Lecture queries
Demonstrate and explain query for specific room availability.

## Conclusion

### References
[1] GMIT. Galway mayo institute of technology - web timetables.
http://timetable.gmit.ie/

[2] Neo Technology Inc. Neo4j: The world’s leading graph database.
https://neo4j.com/

[3] Atomicity Consistency Isolation Durability (ACID) is a concept referring to a database system’s four transaction properties: atomicity, consistency, isolation, and durability.

[4] DB-Engines Ranking of Graph DBMS. DB-Engines. February 2016. Retrieved 2016-02-28

[5] The GNU General Public License (GNU GPL or GPL) is a widely used free software license, which guarantees end users the freedom to run, study, share and modify the software.

[6] The Neo4j Manual v2.1.5.
