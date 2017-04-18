### Sample Data acquisition

As required sample data from GMIT[1] timetable were acquired from timetable.gmit.ie website. My first attempted to get data of current database schema was by contacting person in charge of timetable in GMIT. I managed to contact her and stated my request and awareness of possible security issues getting access to these sensitive data as well. I was referred to her manager which I never got any reply from. That led me to the solution of getting sample data by scraping timetable website using Chome extension Scraper[2]. Extension let you choose which part of website data you want to save. Xpath or jQuery reference are used for data location. As seen on picture bellow.  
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


## Database Schema
Database schema was created to make a transition to new semester or any potential changes easy to implement.  
![Schema](https://github.com/MartinRep/Graph-Theory-Timetable/blob/master/assets/DbSchema.PNG)  

### Departments
Are represented as Nodes and are on a top of the schema tree as they are expected to remain unchanged most of the time. They have label type of name. 

### Programmes
Are represented as Nodes and are directly connected to the Department by relationship _PART_OF_. They have label type of **name** and **semester**. These are used to tight together Department, Group and Modules for period or semester.  

### Modules
Are represented as Nodes and are directly connected to Program by relationship _TOUGHT_IN_ and have a label type of **period** which determine semester in which is the module for the program taught. This enables to make the module available for different Programs in different semesters without of need of duplicated data. 

### Groups
Are represented as Nodes and are directly connected to the Program by relationship _IN_ and have a label type of **name**. This allows keeping the structure of the groups intact when the class is progressing to next year. Just by changing the relationship connection from one Program to another the groups will progress to another year. This can minimalise the need of updating timetable every year if no other major changes occur in the structure of Programmes.  

### Students
Are represented as Nodes and are only directly connected to the Group only by relationship _PART_OF_ type which has a property of **group** and has a labels of type **Lname** as Last Name, **Fname** as First name, **dob** as Date of birth and gNumber as unique GMIT identifier.

### Staff
Are represented as Nodes and are only directly connected to the Module only by relationship _LECTURE_ type. Labels can be expanded to include the number of maximum hours available to work or even specific timeslots. This allows to assign staff to different modules in regards of qualification and their available timeslots.

### Timeslots
Are represented as Relationships between Modules and Rooms. Type of relationship is specific for the day of the week and time. ** The timeslot is a whole one hour.** They have only one property **type** which determines the group of Students affected. Type _Lecture_ applies to all the groups. This must be applied by API logic. Examples: M9 - Monday from 9:00 until Monday @ 10:00, TU12 - Tuesday from 12:00 until Tuesday @ 13:00. This allows modifying of the timetable by dropping only the timeslot relationships and leaving the rest of the database intact and ready for reuse.  

![Populated timetable for one Program](https://github.com/MartinRep/Graph-Theory-Timetable/blob/master/assets/Y3S6%20Software%20Dev%20timetable.PNG)

### References
[1] GMIT. Galway mayo institute of technology - web timetables. http://timetable.gmit.ie/.  
[2] Scraper extension.  https://chrome.google.com/webstore/detail/scraper/mbigbapnjcgaffohmbkdlecaccepngjd  
[3] CSV import https://neo4j.com/developer/guide-importing-data-and-etl/  
[4] Spreadsheet import https://neo4j.com/blog/importing-data-into-neo4j-the-spreadsheet-way/
