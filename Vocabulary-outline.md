The following picture shows classes, properties and instances in the QB4OLAP vocabulary (grey background, *qb4o* prefix) corresponding to QB4OLAP version 1.3. For older versions of the vocabulary refer to diagram files available [here](https://github.com/lorenae/qb4olap/tree/master/diagrams).

Classes and properties from QB are also included (white background, *qb* prefix). Classes in external vocabularies are depicted in light gray font. Arrows are used to represent the range and domain of properties. The label next to each arrow shows the name of the property. Class instances are represented in ovals, and a dashed line is used to connect dimension instances with the class they belong to. White triangles are used to represent *rdfs:subClassOf* relationships.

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
[qb4o:AggregateFunction](VocabularyReference#AggregateFunction) [qb4o:Cardinality](VocabularyReference#Cardinality) 
[qb4o:Hierarchy](VocabularyReference#Hierarchy)
[qb4o:HierarchyStep](VocabularyReference#HierarchyStep)
[qb4o:LevelAttribute](VocabularyReference#LevelAttribute)
[qb4o:LevelMember](VocabularyReference#LevelMember)
[qb4o:LevelProperty](VocabularyReference#LevelProperty)

Properties:        
[qb4o:aggregateFunction](VocabularyReference#aggregateFunction)
[qb4o:cardinality](VocabularyReference#cardinality)
[qb4o:childLevel](VocabularyReference#childLevel)
[qb4o:hasAttribute](VocabularyReference#hasAttribute)
[qb4o:hasID](VocabularyReference#hasID)
[qb4o:hasHierarchy](VocabularyReference#hasHierarchy)
[qb4o:hasLevel](VocabularyReference#hasLevel)
[qb4o:inDimension](VocabularyReference#inDimension)
[qb4o:inLevel](VocabularyReference#inLevel)
[qb4o:isCuboidOf](VocabularyReference#isCuboidOf)
[qb4o:level](VocabularyReference#level)
[qb4o:memberOf](VocabularyReference#memberOf)
[qb4o:parentLevel](VocabularyReference#parentLevel)
[qb4o:pcCardinality](VocabularyReference#pcCardinality)

Instances:                   
[qb4o:Sum](VocabularyReference#Sum)
[qb4o:Avg](VocabularyReference#Avg)
[qb4o:Count](VocabularyReference#Count)
[qb4o:Min](VocabularyReference#Min)
[qb4o:Max](VocabularyReference#Max)
[qb4o:OneToOne](VocabularyReference#OneToOne)
[qb4o:OneToMany](VocabularyReference#OneToMany)
[qb4o:ManyToOne](VocabularyReference#ManyToOne)
[qb4o:ManyToMany](VocabularyReference#ManyToMany)