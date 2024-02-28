# Data Definition Language Schema 

When we start working with a new entity, the first thing we do is defining or modeling that entity. In this document we will see how to model the entity model itself

## Definitions of involved entities and relation ships

```
Entity {
  entityName string pk
  entityTypeEnumId string   
  packageName string
  author string
  description string 
}

Field{
  fieldName string pk
  entityName string pk
  fieldTypeEnumId string
}

Enumeration{
  enumId string pk
  enumTypeId string fk
  parentEnumId string fk
  hasTable boolean
  description string  
}

EnumerationType{
  enumTypeId string pk
  description string
}

Relationship{
  relationName string pk
  entityFrom string fk
  entityTo string fk
  fieldFrom string fk
  fieldTo string fk
  relationTypeEnumId string fk
}

FieldConstraint{
  fieldName string pk
  entityName string pk
  constraintTypeEnumId string pk
}

Entity.entityName > Field.entityName
Entity.entityTypeEnumId > Enumeration.enumId
Field.fieldTypeEnumId > Enumeration.enumId
Enumeration.enumTypeId > EnumerationType.enumTypeId
Enumeration.parentEnumId < Enumeration.enumTypeId
Relationship.relationTypeEnumId > Enumeration.enumId
Relationship.entityFrom > Entity.entityName
Relationship.entityTo > Entity.entityName
Relationship.fieldFrom > Field.fieldName
Relationship.fieldTo > Field.fieldName
FieldConstraint.constraintTypeEnumId > Enumeration.enumId
FieldConstraint.fieldName > Field.fieldName
FieldConstraint.entityName > Entity.entityName

```

## Model

![alt text](image.png)
