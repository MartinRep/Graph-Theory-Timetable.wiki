##  To create database
First, we create **Department** as that node sits on the top of the structural tree.   
``` CREATE (DCSAP:Department {name:"Galway Campus - Dept of Computer Science & Applied Physics"})```  
This node doesn't contain any other information than a name. Further info can be included if necessary.  
Department is created with session variable _DCSAP_ for later reference in creating relationships between Department and Programmes it includes.

To create the **Program**:  
``` CREATE (CSDY3S6:Program {name:"G-KSOFG73 BSc in Computing in Software Development L7 Yr 3 Sem 6"}) ```  
This example includes Module with temporary/query id:_CSDY3S6_, which we use later as a reference.  

To create the **Module**:  
``` CREATE (graph:Module {name:"Graph Theory", lH:2, pH:1, Period:"Y3S2", pRoom:"none"}) ```   
Module Node contains the number of lecture and practical hours, the period of the module this program is thought and any special room required for practical part of the module.  

To create the **Staff**:  
``` CREATE (lect1:Staff {name:"Ian"}) ```   
Staff node contains in this example just the name. More information like maximum hours available to lecture, a full-time/part-part contract can be added and used further with API.

To create the Student **Group**:  
``` CREATE (groupA:Group {name:"Group A"}) ```

To create the **Student**:  
``` CREATE (stu1:Student {Fname:"name1", Lname:"forename1", gNumber:"G00123456", dob:"01/01/1997"}) ```

To create the **Room**:  
``` CREATE (R938:Room {name:"938", capacity:60, location:"Galway Dublin road", type:"lecture"}) ```  

### And now we create relationships between the Nodes we created.  
**We are using temporary references we used creating Nodes. Those are only session/query references. Must be used in the same query!**  

``` CREATE (CSDY3S6)-[:PART_OF]->(DCSAP) ```  
A **Program** is part of a **Department**. 

``` CREATE (graph)-[:TOUGHT_IN {period:['Semester 6']}]->(CSDY3S6) ```  
The **Module** is though in a **Program** and is though in 6 semester of the Program, this gives a space for a change if Module plan changes.

``` CREATE (lect1)-[:LECTURE]->(graph) ```  
The **Staff** is teaching the **Module**. This relationship can be used by multiple lecturers, depending on how many are qualified to teach the Module.  



``` CREATE (stu1)-[:PART_OF{group:['A']}]->(groupA) ```  
The **Student** is part of the sub **Group** student in a class. This solution gives freedom to be part of different groups like societies in a case of Room booking for a special occasion.

``` CREATE (groupA)-[:IN]->(CSDY3S6) ```  
The **Group** is part of the **Program**.  

## Populating the timetable

``` CREATE (graph)-[:W10{type:['Lecture']}]->(R938) ```  
The **Program** is assigned the **Room** with specific relationship _:W10_ which specify timeslot of Wednesday at 10:00.   The type of timeslot can be Lecture for all the groups of Students in the Program or _'Group A'_ for the specific group practical lesson. Here is the **important** part where API must implement logic. When creating a timetable check must be made to ensure the room is available for a particular timeslot. This can be done by checking the existence of _type(timeslot)_ relationship for the room. To prevent overuse of the room relationship number count can be checked.  

**Example**: ``` MATCH  (r:Room{name:'938'})-[tSlot]-() WHERE type(tSlot) <> 'W10' RETURN r.name ```  
_Is the room 938 available on Wednesday at 10:00?_   
Query will return name of the room if the timeslot is available, returns null if it is already occupied.

**Example**: ``` MATCH (r:Room)-[tSlot]-() RETURN r.name,count(tSlot) ```  
This Query will return name of the room with the number of hours already ocupied. 

## Queries
A few example queries.

### Program query
To get the timetable for the specific program. Here's the example for the **G-KSOFG73 BSc in Computing in Software Development L7 Yr 3 Sem 6**:
``` MATCH (p:Program{name:'G-KSOFG73 BSc in Computing in Software Development L7 Yr 3 Sem 6'})-[:TOUGHT_IN]-(m:Module)-[tSlot]-(room) WHERE type(tSlot) <> "TOUGHT_IN" RETURN m.name as module,tSlot as type, type(tSlot) as timeslot, room.name as name ```  
And the result of the query as text:  
 ```
╒═════════════════════════════╤════════════════════╤══════════╤════════╕
│"module"                     │"type"              │"timeslot"│"name"  │
╞═════════════════════════════╪════════════════════╪══════════╪════════╡
│"Server Side RAD"            │{"type":["Group A"]}│"TH15"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Group A"]}│"TH14"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Group B"]}│"TU17"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Group B"]}│"TU16"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Lecture"]}│"W13"     │"997"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Group C"]}│"M16"     │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{"type":["Group C"]}│"M17"     │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Server Side RAD"            │{}                  │"LECTURE" │"Gerard"│
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group C"]}│"TH11"    │"PF18"  │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group B"]}│"TH10"    │"PF18"  │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group B"]}│"TH9"     │"PF18"  │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group C"]}│"TH12"    │"PF18"  │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group A"]}│"TU11"    │"470"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Group A"]}│"TU12"    │"470"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Lecture"]}│"M13"     │"223"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{"type":["Lecture"]}│"M12"     │"223"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Mobile Applications 2"      │{}                  │"LECTURE" │"Damien"│
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group B"]}│"F10"     │"482"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group B"]}│"F9"      │"482"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Lecture"]}│"W16"     │"995"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group C"]}│"TH15"    │"483"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group C"]}│"TH14"    │"483"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group C"]}│"TU11"    │"482"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group C"]}│"TU12"    │"482"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group A"]}│"TU9"     │"481"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Group A"]}│"TU10"    │"481"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{"type":["Lecture"]}│"M10"     │"994"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Database Management Systems"│{}                  │"LECTURE" │"Deidre"│
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Professional Practice"      │{"type":["Lecture"]}│"W11"     │"208"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Professional Practice"      │{}                  │"LECTURE" │"Damien"│
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group B"]}│"TU15"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Lecture"]}│"W15"     │"939"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group B"]}│"TU14"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group C"]}│"TU9"     │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group C"]}│"TU10"    │"436"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group A"]}│"M16"     │"481"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{"type":["Group A"]}│"M17"     │"481"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Software Testing"           │{}                  │"LECTURE" │"Martin"│
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{"type":["Lecture"]}│"F11"     │"482"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{"type":["Group C"]}│"W9"      │"162"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{"type":["Lecture"]}│"W10"     │"938"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{"type":["Group B"]}│"TU12"    │"379"   │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{"type":["Group A"]}│"M14"     │"PF05"  │
├─────────────────────────────┼────────────────────┼──────────┼────────┤
│"Graph Theory"               │{}                  │"LECTURE" │"Ian"   │
└─────────────────────────────┴────────────────────┴──────────┴────────┘  
 ```   

### Room query
To get the timetable for the specific room. Here's the example for the **room 436**:  
``` MATCH (r:Room{name:'436'})-[timeslot]-(module)-[:LECTURE]-(lecturer) return type(timeslot),module.name,lecturer ```  
And the result of the query as text:  
 ```
╒════════════════╤══════════════════╤═════════════════╕  
│"type(timeslot)"│"module.name"     │"lecturer"       │  
╞════════════════╪══════════════════╪═════════════════╡  
│"TH15"          │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TH14"          │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU17"          │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU16"          │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU15"          │"Software Testing"│{"name":"Martin"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU14"          │"Software Testing"│{"name":"Martin"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"M16"           │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"M17"           │"Server Side RAD" │{"name":"Gerard"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU9"           │"Software Testing"│{"name":"Martin"}│  
├────────────────┼──────────────────┼─────────────────┤  
│"TU10"          │"Software Testing"│{"name":"Martin"}│  
└────────────────┴──────────────────┴─────────────────┘  
```   
The **type(timeslot)** represent day and time of lecture TU10 means Tuesday at 10:00.  

### Staff query
To get the timetable for the specific Staff. Here's the example for **Damien** who lecture 2 modules in this example:  
``` MATCH (l:Staff{name:'Damien'})-[:LECTURE]-(m:Module)-[timeslot]-(room) WHERE type(timeslot) <> "TOUGHT_IN" RETURN m.name,type(timeslot), room.name ```   
And the result of the query as text:  
 ```
╒═══════════════════════╤════════════════╤═══════════╕
│"m.name"               │"type(timeslot)"│"room.name"│
╞═══════════════════════╪════════════════╪═══════════╡
│"Professional Practice"│"W11"           │"208"      │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TH11"          │"PF18"     │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TH10"          │"PF18"     │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TH9"           │"PF18"     │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TH12"          │"PF18"     │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TU11"          │"470"      │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"TU12"          │"470"      │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"M13"           │"223"      │
├───────────────────────┼────────────────┼───────────┤
│"Mobile Applications 2"│"M12"           │"223"      │
└───────────────────────┴────────────────┴───────────┘
```   
The **type(timeslot)** represent day and time of lecture M12 means Monday at 12:00.