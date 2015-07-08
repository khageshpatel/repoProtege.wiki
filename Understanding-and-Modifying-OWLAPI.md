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

Now I will discuss modifications to files already existing in java files to introduce new APIs. 

#### OWLOntology.java

Complete source code after modification can be seen [here](https://github.com/khageshpatel/repoProtege/blob/master/owlapi1/api/src/main/java/org/semanticweb/owlapi/model/OWLOntology.java "OWL Ontology"). This class provides for working with an ontology. We introduced following new APIs in this java file.

``` Java

	void addRelation(String name);

	OWLRelation getRelation(String name);
	
	void removeRelation(String name);
	
	boolean doesContainRelation(String name);

	boolean isRelated(OWLClass A, String rel, OWLClass B);
	
	void removeRelated(OWLClass A, String rel, OWLClass B);
	
	Map<OWLRelation, List<OWLClass>> getRelationToClassMap(OWLClass A);
	
	void addRelated(OWLClass A, String rel, OWLClass B);
	
	void printAllRelations();
	
	Set<OWLClass> getAllOwlClasses(OWLClass A);
	
	Map<String,String> getEdgeLabelMap(OWLClass A);
	
	List<OWLRelation> getAllRelations();
	
	void addRelationChangeListner(OWLRelationChangeListener l);
	
	void removeRelationChangeListner(OWLRelationChangeListener l);
```

**Explanation** Each of these lines represent new api that can be accessed from ontology object.
   * *addRelation* Add a relation to ontology where argument passed is URI of relation.
   * *getRelation* Return relation already stored in ontology. Argument passed is URI of relation. Return null if        that relation don't exists in this ontology.
   * *removeRelation* Remove a relation from ontology. Argument passed is URI of relation.
   * *doesContainRelation* Check if this ontology contains a relation whose URI is passed.
   * *isRelated* Check if class A is related to class B by relation whose URI is rel.
   * *removeRelated* Remove relation from class A to class B whose URI is rel.
   * *getRelationToClassMap* Return a map of relation to related classes for class A.
   * *addRelated* Add relation from class A to class B by relation rel.
   * *printAllRelations* Print all relation contained in this ontology. Not useful for others just for debugging purpose.
   * *getAllOwlClasses* Get all owl classes class A is related to.
   * *getEdgeLabelMap* Mainly for use by OWLViz. Return edges that should be included in visualization graph.
   * *getAllRelations* Return all relations defined by user in this ontology.
   * *addRelationChangeListner* Add a relation change listener.
   * *removeRelationChangeListner* Remove a relation change listener.

We have also introduced a interface OWLRelationChangeListener in `api/src/main/java/org/semanticweb/owlapi/model`. You can see its source code [here](https://github.com/khageshpatel/repoProtege/blob/master/owlapi1/api/src/main/java/org/semanticweb/owlapi/model/OWLRelationChangeListener.java "Change Listener"). `relationChanged` method of this interface is called when a relation is changed in current ontology. *addRelationChangeListner* and *removeRelationChangeListner* accepts object implementing this interface.
 


#### OWLOntologyImpl.java

``` Java
	public void addRelation(String name){
		if(name.split("#").length >= 2){
			internals.addRelation(name.split("#")[0],name.split("#")[1]);
		}
		else{
			internals.addRelation("",name);
		}
	}
	
	public void removeRelation(String name){
		if(name.split("#").length >= 2){
			internals.removeRelation(name.split("#")[0],name.split("#")[1]);
		}
		else{
			internals.removeRelation("",name);
		}
	}

	public OWLRelation getRelation(String name){
		if(name.split("#").length >= 2){
			return internals.getRelation(name.split("#")[0],name.split("#")[1]);
		}
		else{
			return internals.getRelation("",name);
		}
	}
	
	public boolean doesContainRelation(String name){
		if(name.split("#").length >= 2){
			return internals.doesContainRelation(name.split("#")[0],name.split("#")[1]);
		}
		else{
			return internals.doesContainRelation("",name);
		}
	}
	
	public boolean isRelated(OWLClass A, String rel, OWLClass B){
		if(rel.split("#").length >= 2){
			return internals.isRelated(A,rel.split("#")[0],rel.split("#")[1],B);
		}
		else{
			return internals.isRelated(A,"",rel,B);
		}
	}
	
	public void removeRelated(OWLClass A, String rel, OWLClass B){
		if(rel.split("#").length >= 2){
			internals.removeRelated(A,rel.split("#")[0],rel.split("#")[1],B);
		}
		else{
			internals.removeRelated(A,"",rel,B);
		}
	}
	
	public Map<OWLRelation, List<OWLClass>> getRelationToClassMap(OWLClass A){
		return internals.getRelationToClassMap(A);
	}

	
	public void addRelated(OWLClass A, String rel, OWLClass B){
		if(rel.split("#").length >= 2){
			internals.addRelated(A,rel.split("#")[0],rel.split("#")[1],B);
		}
		else{
			internals.addRelated(A,"",rel,B);
		}
	}
	
	public void printAllRelations(){
		internals.printRelated();
	}
	
	public Set<OWLClass> getAllOwlClasses(OWLClass A){
		return internals.getAllOwlClasses(A);
	}
	
	public Map<String,String> getEdgeLabelMap(OWLClass A){
		return internals.getEdgeLabelMap(A);
	}

	public List<OWLRelation> getAllRelations(){
		return internals.getAllRelations();
	}
	
	public void addRelationChangeListner(OWLRelationChangeListener l){
		internals.addRelationChangeListner(l);
	}
	
	public void removeRelationChangeListner(OWLRelationChangeListener l){
		internals.removeRelationChangeListner(l);
	}
```