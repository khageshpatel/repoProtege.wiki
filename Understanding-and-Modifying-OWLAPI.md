In this document I will explain code structure and modification needed for supporting our proposed syntax. There are many sub folders inside directory structure of owlapi0 or owlapi1 folder. For our purpose there is not much difference in owlapi-3.5.0 and owlapi-3.5.1. Since Protege is using both the version of owlapi we need to modify both the version in exactly the same manner. You have to make exact modification in both versions. Three important sub folders are:

* `api`: This sub folder includes standard API provided by OWLAPI. You can use apis and data structures from other sub folders by including them.

* `impl`: This sub folder includes implementation of standard APIs in `api` sub folder. It may also include some other java file required by implementations of standard APIs.

* `parsers`: Source code in this directory deals with reading and writing of OWL files.

 I will explain my modification in three steps:

## Data structures & APIs

We introduced three new data structures:

* `OWLRelation`: Stores information regarding new relation created by user. You can take a look at it's source code [here](https://github.com/khageshpatel/repoProtege/blob/master/owlapi1/api/src/main/java/org/semanticweb/owlapi/model/OWLRelation.java "OWLRelation"). We included this file at `api/src/main/java/org/semanticweb/owlapi/model/`. Source code in this file is self explanatory.

* `OWLRelationInstance`: Stores information regarding relation between two concepts created by user. You can take a look at it's source code [here](https://github.com/khageshpatel/repoProtege/blob/master/owlapi1/impl/src/main/java/uk/ac/manchester/cs/owl/owlapi/OWLRelationInstance.java "OWLRelationInstance"). We included this file at `impl/src/main/java/uk/ac/manchester/cs/owl/owlapi/`. Source code in this file is self explanatory.

* `OWLRelationInstanceContainer`: Stores OWLRelationInstance of a OWLClass. You can take a look at it's source code [here](https://github.com/khageshpatel/repoProtege/blob/master/owlapi1/impl/src/main/java/uk/ac/manchester/cs/owl/owlapi/OWLRelationInstanceContainer.java "OWLRelationInstanceContainer"). We included this file at `impl/src/main/java/uk/ac/manchester/cs/owl/owlapi/`. Source code in this file is self explanatory.


