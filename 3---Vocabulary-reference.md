# Levels and Level Members

### LevelAttribute

**Class:** `qb4o:LevelAttribute` **Sub class of:** `rdf:Property`

The class of properties that represent level attributes. 

### LevelProperty

**Class:** `qb4o:LevelProperty` **Sub class of:** `qb:ComponentProperty`

The class of components which represent the levels of a dimension. 

### LevelMember

**Class:** `qb4o:LevelMember` **Sub class of:** `skos:Concept`

The class of components which represent the level members. 

### level

**Property:** `qb4o:level ( qb4o:LevelProperty -> qb:ComponentProperty )`

An alternative to `qb:ComponentProperty` which makes explicit that the component is a level. 

### inLevel

**Property:** `qb4o:inLevel ( qb4o:LevelAttribute -> qb4o:LevelProperty )`

Indicates to which level the level attribute belongs. 

### hasAttribute

**Property:** `qb4o:hasAttribute ( qb4o:LevelProperty -> qb4o:LevelAttribute )`

A property to indicate which are the attributes of a level.

### hasID

**Property:** `qb4o:hasID ( qb4o:LevelProperty -> qb:AttributeProperty ) `

A property that indicates which attribute allows to identify level members. Used in ROLAP to QB4OLAP data conversion.


### memberOf

**Property:** `qb4o:memberOf ( qb4o:LevelMember -> qb4o:LevelProperty )`

Indicates to which level the level member belongs.


# Dimension hierarchies

### Hierarchy

**Class:** `qb4o:Hierarchy` 

The class of components which represent the dimension hierarchies. 

### HierarchyStep

**Class:** `qb4o:HierarchyStep` 

A class that represents parent-child relationships between levels in hierarchies as. 


### inDimension

**Property:** `qb4o:inDimension ( qb4o:Hierarchy -> qb:DimensionProperty )`

Indicates to which dimension the hierarchy belongs to. 

### inHierarchy

**Property:** `qb4o:inHierarchy ( qb4o:HierarchyStep -> qb4o:Hierarchy )`

Indicates to which hierarchy a hierarchy step belongs to to.

### hasHierarchy

**Property:** `qb4o:hasHierarchy ( qb:DimensionProperty ->  qb4o:Hierarchy  )`

Indicates which are the hierarchies in a dimension. 

### hasLevel

**Property:** `qb4o:hasLevel ( qb4o:HierarchyProperty -> qb4o:LevelProperty )`

Indicates to which hierarchies the level belongs to. 

### childLevel

**Property:** `qb4o:childLevel ( qb4o:HierarchyStep ->  qb4o:LevelProperty )`

A property that allows to specify the *child level* component in a  `qb4o:HierarchyStep`


### parentLevel

**Property:** `qb4o:parentLevel ( qb4o:HierarchyStep ->  qb4o:LevelProperty )`

A property that allows to specify the *parent level* component in a `qb4o:HierarchyStep`

#Rollup relationships

### RollupProperty

**Class:** `qb4o:RollupProperty` **rdf:type** `owl:TransitiveProperty`

The class of properties which represent the rollup relationships.

### rollup

**Property:** `qb4o:rollup ( qb4o:HierarchyStep -> qb4o:RollupProperty )`

Indicates the predicate that implements the rollup relationship in a hierarchy step.

# Aggregate Functions

### AggregateFunction

**Class:** `qb4o:AggregateFunction` **Sub class of:** `rdfs:Class`

The class of components that represent aggregate functions that are applied to compute measure aggregate values. 

### aggregateFunction

**Property:** `qb4o:aggregateFunction ( qb:ComponentSpecification -> qb4o:AggregateFunction )`

Indicates which aggregate function has to be applied to obtain measure aggregate values for a certain measure in a cube. 

### Sum

**Instance:** `qb4o:Sum` **Instance of:** `qb4o:AggregateFunction`

An aggregate function that returns the numeric value obtained by adding a set of numeric values.

### Avg

**Instance:** `qb4o:Avg` **Instance of:** `qb4o:AggregateFunction`

An aggregate function that returns the arithmetic mean of a set of numeric values. 


### Count

**Instance:** `qb4o:Count` **Instance of:** `qb4o:AggregateFunction`

An aggregate function that returns the number of elements in a set of elements (the cardinality of the set). 

### Min

**Instance:** `qb4o:Min` **Instance of:** `qb4o:AggregateFunction`

An aggregate function that returns the minimum element in a set of elements, where a partial order is defined. 

### Max

**Instance:** `qb4o:Max` **Instance of:** `qb4o:AggregateFunction`

An aggregate function that returns the maximum element in a set of elements, where a partial order is defined. 

# Cardinality Restrictions

### Cardinality

**Class:** `qb4o:Cardinality` **Sub class of:** `rdfs:Class`

The class of components that represent cardinality restrictions in the model.
 

### cardinality

**Property:** `qb4o:cardinality ( qb:ComponentSpecification -> qb4o:Cardinality )`

Indicates which cardinality restriction applies to a fact-level relationship.

### pcCardinality

**Property:** `qb4o:pcCardinality ( qb4o:HierarchyStep -> qb4o:Cardinality )`

Indicates which cardinality restriction applies to a step in a parent-child relationship.


### OneToOne

**Instance:** `qb4o:OneToOne` **Instance of:** `qb4o:Cardinality`

Represents a cardinality constraint in a relation R(A,B) stating that each element a in A can be related to exactly 1 b in B via R, and viceversa.

### OneToMany

**Instance:** `qb4o:OneToMany` **Instance of:** `qb4o:Cardinality`

Represents a cardinality constraint in a relation R(A,B) stating that each element a in A can be related to more than one b in B.

### ManyToOne

**Instance:** `qb4o:ManyToOne` **Instance of:** `qb4o:Cardinality`

Represents a cardinality constraint in a relation R(A,B) stating that each element b in B can be related  to exactly 1 a in A via R.


### ManyToMany

**Instance:** `qb4o:ManyToMany` **Instance of:** `qb4o:Cardinality`

Represents a cardinality constraint in a relation R(A,B) stating that each element a in A can be related to more than one b in B and viceversa

# Data cubes and Cuboids

### isCuboidOf

**Property:** `qb4o:isCuboidOf ( qb:DataStructureDefinition -> qb:DataStructureDefinition )`

Indicates to which data cube a cuboid corresponds.