### Sample Data acquisition

As required sample data from GMIT[1] timetable were acquired from timetable.gmit.ie website. My first attempted to get current database schema by contacting person in charge of timetable in GMIT. She referred me to her manager which I never got any reply from, that let me get sample data by scraping timetable website using Chome extension Scraper[2]. Extension let you choose which part of website data you want to save. Xpath or jQuery reference are used for data location. As seen on picture bellow.  
![Scraper](https://github.com/MartinRep/Graph-Theory-Timetable/blob/master/assets/Scraper_Programmes.PNG)

This data helped me to create prototype Database for testing purposes, but this method is inefficient for acquiring larger, more complex data structures.

Neo4j provide few methods to migrate data from relational databases. Data can be imported from CSV[3] or spreadsheet format files[4]. The absence of current GMIT timetable database schema makes cypher example impossible.

The rest of the prototype data to created students and relationships between them and groups was accomplished by simple javascript. 
``` var students = [];  
   for (var index = 0; index < 30; index++) {  
        var student = "CREATE (stu" + index + ":Student {Fname:\"name" + index + "\", Lname:\"forename" + index + "\", gNumber:\"G0" + index + "23456\", dob:\"01/01/1997\"})<br\>";  
        students.push(student);  
    }  
    for (var index = 1; index < 11; index++) {  
        var student = "CREATE (stu" + index+")-[:PART_OF{group:['A']}]->(groupA)<br\>";  
        students.push(student);  
    }  
    for (var index = 12; index < 21; index++) {  
        var student = "CREATE (stu" + index+")-[:PART_OF{group:['B']}]->(groupB)<br\>";  
        students.push(student);  
    }  
    for (var index = 22; index < 30; index++) {  
        var student = "CREATE (stu" + index+")-[:PART_OF{group:['C']}]->(groupC)<br\>";  
        students.push(student);  
    } 
```

### Create database
First, we create Department as that node sits on the top of the structural tree.   
``` CREATE (DCSAP:Department {name:"Galway Campus - Dept of Computer Science & Applied Physics"})```  
This node doesn't contain any other information than a name. Further info can be included if necessary.  
Department is created with session variable _DCSAP_ for later reference in creating relationships between Department and Programmes it includes.

To create the Program:  
``` CREATE (CSDY3S6:Program {name:"G-KSOFG73 BSc in Computing in Software Development L7 Yr 3 Sem 6"}) ```  
This example includes Module with temporary/query id:_CSDY3S6_, which we use later as a reference.  

To create the Module:  
``` CREATE (graph:Module {name:"Graph Theory", lH:2, pH:1, Period:"Y3S2", pRoom:"none"}) ```   
Module Node contains the number of lecture and practical hours, the period of the module this program is thought and any special room required for practical part of the module.  

To create the Staff:  
``` CREATE (lect1:Staff {name:"Ian"}) ```   
Staff node contains in this example just the name. More information like maximum hours available to lecture, a full-time/part-part contract can be added and used further with API.



### Student queries
Demonstrate and explain query for individual student timetable.

### Room queries
Demonstrate and explain query for specific room availability.

### Lecture queries
Demonstrate and explain query for specific room availability.

### Use of Graph database.
!Include advantages for creating a new timetable, only by dropping relations, keeping all nodes.!

### References
[1] GMIT. Galway mayo institute of technology - web timetables. http://timetable.gmit.ie/.  
[2] Scraper extension.https://chrome.google.com/webstore/detail/scraper/mbigbapnjcgaffohmbkdlecaccepngjd  
[3] CSV import https://neo4j.com/developer/guide-importing-data-and-etl/  
[4] Spreadsheet import https://neo4j.com/blog/importing-data-into-neo4j-the-spreadsheet-way/