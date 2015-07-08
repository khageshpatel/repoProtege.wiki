In this document I will explain code structure and modification needed for supporting our proposed syntax. There are many sub folders inside directory structure of owlapi0 or owlapi1 folder. For our purpose there is not much difference in owlapi-3.5.0 and owlapi-3.5.1. Since Protege is using both the version of owlapi we need to modify both the version in exactly the same manner. You have to make exact modification in both versions. Three important sub folders are:

* `api`: This sub folder includes standard API provided by OWLAPI. You can use apis and data structures from other sub folders by including them.

* `impl`: This sub folder includes implementation of standard APIs in `api` sub folder. It may also include some other java file required by implementations of standard APIs.

* `parsers`: Source code in this directory deals with reading and writing of OWL files.

 