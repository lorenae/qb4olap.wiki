The following picture shows classes, properties and instances in the QB4OLAP vocabulary (grey background, *qb4o* prefix) corresponding to QB4OLAP version 1.3. For older versions of the vocabulary refer to diagram files available [here](https://github.com/lorenae/qb4olap/tree/master/diagrams).

We follow a graphical notation similar to the one used to represent [QB vocabulary] (http://www.w3.org/TR/vocab-data-cube/#outline). Classes and properties from QB are also included (white background, *qb* prefix). Classes in external vocabularies are depicted in light gray font. Arrows are used to represent the range and domain of properties. The label next to each arrow shows the name of the property. Class instances are represented in ovals, and a dashed line is used to connect dimension instances with the class they belong to. White triangles are used to represent *rdfs:subClassOf* relationships.

![QB4OLAP version 1.3](https://raw.githubusercontent.com/lorenae/qb4olap/master/diagrams/qb4olap.1.3_web.png)


## Vocabulary index

### Classes and properties from QB

Classes:
[qb:Attachable](http://www.w3.org/TR/vocab-data-cube/#ref_qb_Attachable) 
[qb:AttributeProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_AttributeProperty) 
[qb:CodedProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_CodedProperty) 
[qb:ComponentProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_ComponentProperty) 
[qb:ComponentSet](http://www.w3.org/TR/vocab-data-cube/#ref_qb_ComponentSet) 
[qb:ComponentSpecification](http://www.w3.org/TR/vocab-data-cube/#ref_qb_ComponentSpecification) 
[qb:DataSet](http://www.w3.org/TR/vocab-data-cube/#ref_qb_DataSet) 
[qb:DataStructureDefinition](http://www.w3.org/TR/vocab-data-cube/#ref_qb_DataStructureDefinition) 
[qb:DimensionProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_DimensionProperty) 
[qb:MeasureProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_MeasureProperty) 
[qb:Observation](http://www.w3.org/TR/vocab-data-cube/#ref_qb_Observation) 
[qb:Slice](http://www.w3.org/TR/vocab-data-cube/#ref_qb_Slice) 
[qb:SliceKey](http://www.w3.org/TR/vocab-data-cube/#ref_qb_SliceKey)

Properties:
[qb:attribute](http://www.w3.org/TR/vocab-data-cube/#ref_qb_attribute) 
[qb:codeList](http://www.w3.org/TR/vocab-data-cube/#ref_qb_codeList) 
[qb:component](http://www.w3.org/TR/vocab-data-cube/#ref_qb_component) 
[qb:componentAttachment](http://www.w3.org/TR/vocab-data-cube/#ref_qb_componentAttachment) 
[qb:componentProperty](http://www.w3.org/TR/vocab-data-cube/#ref_qb_componentProperty_LC) 
[qb:componentRequired](http://www.w3.org/TR/vocab-data-cube/#ref_qb_componentRequired) 
[qb:concept](http://www.w3.org/TR/vocab-data-cube/#ref_qb_concept) 
[qb:dataSet](http://www.w3.org/TR/vocab-data-cube/#ref_qb_dataSet_LC) 
[qb:dimension](http://www.w3.org/TR/vocab-data-cube/#ref_qb_dimension) 
[qb:measure](http://www.w3.org/TR/vocab-data-cube/#ref_qb_measure) 
[qb:measureDimension](http://www.w3.org/TR/vocab-data-cube/#ref_qb_measureDimension) 
[qb:measureType](http://www.w3.org/TR/vocab-data-cube/#ref_qb_measureType) 
[qb:observation](http://www.w3.org/TR/vocab-data-cube/#ref_qb_observation_LC) 
[qb:order](http://www.w3.org/TR/vocab-data-cube/#ref_qb_order) 
[qb:slice](http://www.w3.org/TR/vocab-data-cube/#ref_qb_slice_LC) 
[qb:sliceKey](http://www.w3.org/TR/vocab-data-cube/#ref_qb_sliceKey_LC) 
[qb:sliceStructure](http://www.w3.org/TR/vocab-data-cube/#ref_qb_sliceStructure) 
[qb:structure](http://www.w3.org/TR/vocab-data-cube/#ref_qb_structure) 
[qb:subSlice](http://www.w3.org/TR/vocab-data-cube/#ref_qb_subSlice)

### Classes, properties and instances in QB4OLAP

Classes:
[qb4o:AggregateFunction](Vocabulary-reference#aggregatefunction) 
[qb4o:Cardinality](Vocabulary-reference#cardinality) 
[qb4o:Hierarchy](Vocabulary-reference#hierarchy)
[qb4o:HierarchyStep](Vocabulary-reference#hierarchystep)
[qb4o:LevelAttribute](Vocabulary-reference#levelattribute)
[qb4o:LevelMember](Vocabulary-reference#levelmember)
[qb4o:LevelProperty](Vocabulary-reference#levelproperty)
[qb4o:RollupProperty](Vocabulary-reference#rollupproperty)

Properties:        
[qb4o:aggregateFunction](Vocabulary-reference#aggregatefunction)
[qb4o:cardinality](Vocabulary-reference#cardinality)
[qb4o:childLevel](Vocabulary-reference#childlevel)
[qb4o:hasAttribute](Vocabulary-reference#hasattribute)
[qb4o:hasID](Vocabulary-reference#hasid)
[qb4o:hasHierarchy](Vocabulary-reference#hashierarchy)
[qb4o:hasLevel](Vocabulary-reference#haslevel)
[qb4o:inDimension](Vocabulary-reference#indimension)
[qb4o:inLevel](Vocabulary-reference#inlevel)
[qb4o:isCuboidOf](Vocabulary-reference#iscuboidof)
[qb4o:level](Vocabulary-reference#level)
[qb4o:memberOf](Vocabulary-reference#memberOf)
[qb4o:parentLevel](Vocabulary-reference#parentlevel)
[qb4o:pcCardinality](Vocabulary-reference#pccardinality)
[qb4o:rollup](Vocabulary-reference#rollup)

Instances:                   
[qb4o:Sum](Vocabulary-reference#sum)
[qb4o:Avg](Vocabulary-reference#avg)
[qb4o:Count](Vocabulary-reference#Count)
[qb4o:Min](Vocabulary-reference#Min)
[qb4o:Max](Vocabulary-reference#Max)
[qb4o:OneToOne](Vocabulary-reference#OneToOne)
[qb4o:OneToMany](Vocabulary-reference#OneToMany)
[qb4o:ManyToOne](Vocabulary-reference#ManyToOne)
[qb4o:ManyToMany](Vocabulary-reference#ManyToMany)