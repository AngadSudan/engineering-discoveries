# Graph Database (Neo4j)

## Basic of GraphDB

A graph database is a database that is commonly used for creating user based relations. The major usecases for neo4j are going to be the following.
 - recommendation engine 
 - knowledge graphs 
 - network Monitoring 

Graph databases, just like databases (relational, document) have their own query language and so the language used to query graph database if called `cypher query`. 

In graph database, we have 
 - entities as nodes 
 - key-contstraints by path 
 - and relationships to determine how 2 nodes will be connected.

### Nodes 
The data entity in a Neo4j graph database is called nodes. Nodes are refered using `()`
These properties have something called properties for example a node `person` can have a property `name`. 

### Relationships 
Nodes in a  graph are connected with each others via relationships. A relationship must have a start node and an end node and exact one type. 

Represented by `-->` indicating the direction of relations 
example person[{name:friend1}]-isFollowing->person[{name:friend2}]
means that friend1 is following friend2 

### Paths 
paths in cypher consist of connected nodes and relations. 

## Basic queries 

### Creating a data model 
for our example we are going to start with the following datamodel. 

User {name:'',id:''}
Skills {name:''}
Jobs {id:'',name:''}
Projects {id:'',name:''}


For these nodes the relations are going to be developed as follows 
 - user IS_FRIENDS_WITH user 
 - user HAS_BUILT Projects 
 - Projects HAS_SKILLS Skills 
 - jobs HAS_SKILLS Skills 

### Creating a Node 
Inorder to create a node here, we need to run the following query
``` 
CREATE (u:User {id:'',name:''})
```
This query will create a single node of Type user with the data inside of the node here for further querying. 

Inorder to create multiple of these Nodes you can run the following query 
```
    CREATE (u:User {id:'',name:''}),(p:User {id:'',name:''})
```

### Reading a Node 

Inorder to fetch some data from the user we can do that following 

```
    MATCH (n:Person)
    return n;
```

this is equivalent to `SELECT * FROM Person`

Now if i want to query the user based on some field then the criteria comes 

```
    MATCH (n:Person {id:""})
    return n;
```

this is equivalent to `SELECT * FROM Person WHERE id=""`

### Finding Connected Nodes 

the way to find the connected nodes is going to be in a fixed manner 
```
    MATCH (n:Person)-[r:Relation]->(n:Person)
    return n,r,p;
```

### Deleting a Node 
the way to delete a node inside of you database is usually 
```
    MATCH (n)
    DETACH DELETE n
```

--- 

## Creating of the Database 

### User node generation 
for creating of usernodes, we are going to start with 5 nodes follow along with this query 

```
    CREATE (p:User {name:"angad",id:"1"}),(a:User {name:"adheesh",id:"2"}),(aa:User {name:"aayush",id:"3"}),(ad:User {name:"aadarsh",id:"4"}),(av:User {name:"angadveer",id:"5"})
```

check for the node generation by running the select query 

```
    MATCH (p:User)
    return p;
```


### Skills generation 
for our query, we are going to perform query like - `python`,`js`,`java`,`typescript`,`react`,`nodejs`,`nextjs`

```
    CREATE (s:Skill {name:"python"}),(s1:Skill {name:"js"}),(s2:Skill {name:"java"}),(s3:Skill {name:"typescript"}),(s4:Skill {name:"react"}),(s5:Skill {name:"nodejs"}),(s6:Skill {name:"nextjs"})
```

### Creating projects 
for building of projects, we would be building 2 projects octodock and daksh, use the commands following 

```
    CREATE (p:Project {id:"1",name:"octodock"}),(p2:Project {id:"2",name:"daksh"})
```

### Binding user and Projects
 
now we are going to bind the skills and users with the relation 
```
MATCH (u:User {name:"angad"})
MATCH (p:User {name:"octodock"})
CREATE (u)-[:HAS_BUILT]->(p)
CREATE (p)-[:BUILT_BY]->(u)

```

check the relation by running MATCH
```
    MATCH (u:User)-[r]-(p:Project)
    return u,r,p
```


similarly we will be biding the other skills 
```
    MATCH (p:Project {name:"octodock"})
CREATE (p)-[:HAS_SKILL]->(s:Skill {name:"js"}),(p)-[:HAS_SKILL]->(s2:Skill {name:"nodejs"}),(p)-[:HAS_SKILL]->(s3:Skill {name:"typescript"}),(p)-[:HAS_SKILL]->(s4:Skill {name:"react"})
```



