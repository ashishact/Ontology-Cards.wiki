Welcome to the Ontology-Cards wiki!
===================================

## Abstract
A wealth of semantic linked data is available a RDF . DBpedia alone contains several billions of triples. 

Here is a breakdown of instances in DBpedia.

| Class	Instances     | Instances per class |
| --------------------|---------------------|
| Resource (overall)  | 4,233,000           |
| Place	              | 735,000             |
| Person	      | 1,450,000           |
| Work	              | 411,000             |
| Species	      | 251,000             |
| Organisation	      | 241,000             |

And this data is accessible through SPARQL endpoints through the [SPARQL](https://www.w3.org/TR/rdf-sparql-query/) query language. In addition to being a widely-adopted W3C standard, the advantages of SPARQL are its expressivity, and its scalability for large RDF stores thanks to highly optimized SPARQL engines (e.g., Virtuoso, Jena TDB). Its main drawback is that writing SPARQL queries is a tedious and error-prone task, and is largely unaccessible to most potential users of semantic data.

And so it becomes important to develop intutive ways of accessing this data while hiding complexity of the SPARQL query language.

> Ontology-Cards is an exploratory search application to perform semantic query over the DBpedia graph. Currently it supports property conjunction and object comparision (only if data type is 'typed-literal')

what it means is, you can ask a query like this:
```bash
All Scientist with birthplace England and almaMater Cambridge and knownFor Math
```

  ![all scientist birthplace london almamater cambridge knownfor math](https://cloud.githubusercontent.com/assets/1690108/14447172/bc431196-007a-11e6-9c39-2a0c9e7d49c2.PNG)

or

```bash
  All River with country India and length greater than 2000
```
![all river with country india and length greater than 2000](https://cloud.githubusercontent.com/assets/1690108/14444862/2f86f20e-0066-11e6-9252-33d2bb3b4c14.PNG)

The DBpedia ontology currently covers 685 classes and are described by 2,795 different properties. Ontology-Cards tries to access all these classes, their properties and instances with controlled natural language query. Its a faceted query builder; at each query stage it provides suggestions to refine the next terms of query until it reaches the final query string or it meets a deadend because of unavailable data.

## Libraries Used
1. Durandal js , Knockout js for front end
2. Gridstack for card view
3. Tripplestore js for storing RDF tripples in browser
4. Jquery, Lodash, Jquery UI
5. Compendium js for POS tagging
6. Require js for script loading
7. PouchDB for local database

## Services Used
1. DBpedia SPARQL endpoint
2. Wikipedia/Wikidat API
3. DBpedia Lookup service

This wiki is organised as following

1. Exploratory search
  - Query type
  - Query Templates
  - Context stack
  - Ontology
    - Domain
    - Range
    - properties
    - Datatype
    - Transitive Class Relation with rdfs:subClassOf
  - SPARQL query genaration from Context Stack
  - Mediawiki Entity Search
  - Caching
  - Tripplestore
  

2. Interface
  - Frame
    -FrameModel
    -FrameView
      - Card
        - Adding New Card
        - Adding Existing Card
        - Editing card
          - Through Command
          - Throught Interface (ContentEditable)
        - Saving Card
        - Removing Card
        - Deleting Card
        - Copy/Paste Card
  - State
  - Commandline
    - Commands
    - Command Suggestions
    - Command Commit

3. Database
  - Card Loading 
  - Card Saving
  - FrameView Loading
  - Updating FrameView
  - Card Title search
  
