Welcome to the Ontology-Cards wiki!
===================================

This wiki has technical documentation. For user documentation visit [Ontology-Cards](https://github.com/ashishact/Ontology-Cards/blob/master/README.md)

**This wiki is a work in progress**
### Demo videos
- [Class Search](https://www.youtube.com/watch?v=nhB9rJ1hFo0&list=PLq5JctMvBxongdOiFyXRARcB9iesiVsGm)
- [Instance Search](https://www.youtube.com/watch?v=JXPvDilPoCI&index=2&list=PLq5JctMvBxongdOiFyXRARcB9iesiVsGm)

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

--------------------------------

## Libraries Used
1. [Durandal js](http://durandaljs.com/) , [Knockout js](http://knockoutjs.com/) for front end
2. [Gridstack](http://troolee.github.io/gridstack.js/) for card view
3. [Triplestore js](https://www.w3.org/2013/04/semweb-html5/triplestoreJS/) for storing RDF tripples in browser
4. Jquery, Lodash, Jquery UI
5. [Compendium js](https://github.com/Ulflander/compendium-js) for POS tagging
6. [Require js](http://requirejs.org/) for script loading
7. [PouchDB](https://pouchdb.com/) for local database

## Services Used
1. [DBpedia SPARQL endpoint](http://dbpedia.org/sparql/)
2. Wikipedia/Wikidat API
3. DBpedia Lookup service


### PREFIXES
  Some prefixes used in this wiki

     dbo: <http://dbpedia.org/ontology/>
     dbp: <http://dbpedia.org/property/>
     rdfs: <http://www.w3.org/2000/01/rdf-schema#>
     dbr: <http://dbpedia.org/resource/>
     xsd: <http://www.w3.org/2001/XMLSchema#>

This wiki is organised as following

  1. [Exploratory search](#Exploratory-search)
    - [Ontology](#Ontology)
      - [Class](#Class)
      - [Instances](#Instances)
      - [Properties](#Properties)
      - [Relations](#Relations)
      - [Domain/Range](#Domain/Range)
      - [Datatype](#Datatype)
      - [Transitive Class Relation](#Transitive-Class-Relation)
      - [DBpedia Ontology](#DBpedia-Ontology)
    - [Query type and Templates](#Query-type-and-Templates)
        1. [Class based](#Class-based)
        2. [Instance based](#Instance-based)
    - [Context Stack](#Context-Stack)
    - [Sparql Query generation](#Sparql-Query-generation)
  2. [Interface](#Interface)
    - [Frame](#Frame)
      -[FrameModel](#FrameModel)
      -[FrameView](#FrameView)
        - [Card](#)
          - [Adding New Card](#)
          - [Adding Existing Card](#)
          - [Editing card](#)
            - [Through Command](#)
            - [Throught Interface (ContentEditable)](#)
          - [Saving Card](#)
          - [Removing Card](#)
          - [Deleting Card](#)
          - [Copy/Paste Card](#)
    - [State](#)
    - [Commandline](#)
      - [Commands](#)
      - [Command Suggestions](#)
      - [Command Commit](#)
  3. [Database](#)
    - [Card Loading](#)
    - [Card Saving](#)
    - [FrameView Loading](#)
    - [Updating FrameView](#)
    - [Card Title search](#)

--------------------------------

  <a name="Exploratory-search"></a>
  1. Exploratory search

    The main Purpose of Ontology-Cards is to be able to query an Ontology defined graph, with Classes and its properties. Some concept about Ontology wrt to Ontology-Cards is listed below
    
    <a name="Ontology"></a>
    - Ontology

        >An Ontology is an explicit, formal specification of a shared conceptualization. Ontology deals with what things are, what entities exist or may be said to exist, and how such entities may be grouped, related within a hierarchy and subdevided according to similarities and differences.

      <a name="Class"></a>
      - Class: Concepts that are also called type, sort, category, and kind – can be defined as an extension or an intension. According to an extensional definition, they are abstract groups, sets, or collections of objects. According to an intensional definition, they are abstract objects that are defined by values of aspects that are constraints for being member of the class

            Example: Person, Place, Language

      <a name="Instances"></a>
      - Individuals (instances) are the basic, "ground level" components of an ontology. The individuals in an ontology may include concrete objects such as people, animals, tables, automobiles, molecules, and planets, as well as abstract individuals such as numbers and words 

            Example: Barck Obama, Thiland, German 

      <a name="Properties"></a>
      - Properties: Objects in an ontology can be described by relating them to other things, typically aspects or parts. These related things are often called property.

            Example: name, size, birth date

      <a name="Relations"></a>
      - Relations: defines how objects are related to other objects. Typically a relation is of a particular type (or class) that specifies in what sense the object is related to the other object in the ontology

            Example: father of, successor of, president of
        
      <a name="Domain/Range"></a>
      - Domain/Range
          Each property has two very crucial relation (for Ontology-Cards), its domain and range. A property maps from a domain to a range. For Example the property birthPlace maps from Person to Place. So the property birthPlace has domain Person and range Place.

      <a name="Datatype"></a>
      - Datatype: datatypes defines properties of different class of data. DBpedia heavily uses the XML datatype to anotate its data. For example density of a Chemical substance has datatype xsd:double or the number of moon of a Planet has datatype xsd:integer

      <a name="Transitive-Class-Relation"></a>
      - Transitive Class Relation with rdfs:subClassOf
          Ontology-Cards uses the rdfs:subClassOf property to make sense of hierarchy between class. An instance of Class Scientist is also an instance of class Person. And that is possible because the class Scientist is defined as a subClassOf class Person.
            
            ```bash
              dbo:Scientist rdfs:subClassOf dbo:Person.
              dbo:Person rdfs:subClassOf dbo:Agent.
              dbo:Agent rdfs:subClassOf dbo:Thing.
            ```

            Hence all properties of dbo:Thing, dbo:Agent, dbo:Person applies to dbo:Scientist.



      <a name="DBpedia-Ontology"></a>
      - DBpedia Ontology

          The DBpedia Ontology is a shallow, cross-domain ontology, which has been manually created based on the most commonly used infoboxes within Wikipedia. it uses the W3C Standard OWL (Web Ontology Language) for schema definition.

          Not all data in DBpedia has a domain and range. All properties with prefix [http://dbpedia.org/property/](http://dbpedia.org/property/) donot have a domain or range. for example the property [http://dbpedia.org/property/birthDate](http://dbpedia.org/property/birthDate) only has a [rdfs:type](https://www.w3.org/1999/02/22-rdf-syntax-ns#type) and [rdfs:label](https://www.w3.org/2000/01/rdf-schema#label). While all properties defined with prefix [http://dbpedia.org/ontology/](http://dbpedia.org/ontology/) has domain and range defined.


          Ontology-Cards exploits the DBpedia ontology's domain and range properties. When domain and range are not available it uses the SPARQL query to construct a temporary domain/range.

          SPARQL: SPARQL Protocol For RDF Query Language. SPARQL is a query language to access RDF data.
          RDF: Resource Description Framework. A information modeling format used to represent linked data.


  
    <a name="Query-type-and-Templates"></a>
    - Query type and Templates

      Currently OC (Ontology-Cards) only supports Class based search and direct Instance search
        
        <a name="Class-Search"></a>
        1. Class search
          
          Class based search follows the template
          ```bash
            All ClassA property1 object1
                  and property2 object2
                  and property3 object3
                  ...
                  ...
          ```
          where property* has rdfs:domain as ClassA and rdfs:range some Class of which object* is an Instance. Each property is directly taken form the DBpedia graph and no lexicon is supported to make it more natural. For example: Even though "born in" has same meaning as "birthPlace" only the later will be accepted in the query. Later on I do plan to include a lexicon to map properties from natural language to the one defined by the Ontology.

          A "with" keyword can be added before the property. For example: "All Person with birthplace..."

          For comparative statement "greater than | more than | less than | smaller than" can be added before the object. For example: "All River with length greater than...."
          
          The comparative statement is used only in case of "typed-literal" See more in the datatype section

        <a name="Instance-search"></a>
        2. Instance search

          Instance search is done through wikimedia prefix search API to get the initial subject. After the initial subject is selected it follows the following template.
          
          ```bash
            subject0. property0. object0(subject1). property1 object1(subject2). ...
          ```
          When a request for a Card is made the last subject is selected and a Card is generated from its iri.

    <a name="Context-stack"></a>
    - Context stack

        Context stack is a special data structure to store each part of the "Class property object" tripple. Here is a json schema of a single Context stack
        
        ```bash
          All person with birthplace japan
        ```
        
        ```javascript
          {
            class:{
              iri:'dbo:Person',
              key:'0.1.4',
              raw:'person',
              built:true
            },
            predicate:{
              iri:'dbo:birthPlace',
              raw:'birthplace'
              built:true
            }
            object:{
              iri'dbr:Japan',
              type:'uri',
              raw:'japan',
              built:true,
              datatype:undefined,
              suggestions:Array[20],
              comparator
            },
            instance:{
              iri:'dbr:Akira_Inoue',
              type:'uri',
              built:true,
              suggestion:Array[20]
            }
          }
        ```

    <a name="SPARQL-query-genaration"></a>
    - SPARQL query genaration from Context Stack
        Context stack is used to generate SPARQL query that is sent to the graph endpoint. The context stack is travesed sequencially from 0 to length of the stack. First the class iri is used to state the instance as a type of class. For exmple
        
        ```bash
          All person with birthplace japan
        ```

          class iri is "dbo:Person"
          property iri is "dbo:birthPlace"
          object iri is "japan"

        from this the initial SPARQL query is constructed as

        - To get object suggestions
        
        ```bash
          ?instance a dbo:Person.
          ?instance dbo:birthPlace ?object1460641404293.
        ```

        the string "1460641404293" in the query is an id to keep track of the query because all queries are async. It is generated using Date.now();
        
        The above query will give all place which is a birthplace of some Person. In order to filter "japan". We add a sparql filter term.

        ```bash
          ?instance a dbo:Person.
          ?instance dbo:birthPlace ?object1460641404293.
          FILTER( regex(str(?object1460641404293), 'japan', i )
        ```
          And that will generate dbr:Japan as suggestion.

        - To get instance results after object is set to dbr:Japan

        ```bash
          ?instance1460641404293 a dbo:Person.
          ??instance1460641404293 dbo:birthPlace dbr:Japan
        ```

    <a name="Mediawiki-Entity-Search"></a>
    - Mediawiki Entity Search
    - Card generation
    - Caching
    - Tripplestore
  
<a name="Interface"></a>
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

<a name="Database"></a>
3. Database
  - Card Loading 
  - Card Saving
  - FrameView Loading
  - Updating FrameView
  - Card Title search
  