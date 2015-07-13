In this section I will explain modifications to Protege. First lets see at directory structure of protege:

* `protege/org.protege.common` Contains some common source code used by other applications. We don't need to modify it.
* `protege/org.protege.editor.core.application` Contains source code for core application. It provides all necessary functionality like supporting new plugin, providing apis to external plugins and interacting with OWLAPI. 
* `protege/org.protege.editor.owl` All UI for editing ontology objects like introducing new classes and etc are provided by this API.

There are excellent sources in web to understand how to create plugin for protege. My explanation will be no where near them but I will try to explain as much as I can. 
There are various kinds of extension points provided by Protege to allow plugins to extend functionality of protege. Every plugin must have a plugin.xml file which declares what kind of functionality that plugin is extending. Every plugin must have something like this:

``` xml

   <extension id="ExampleWorkspaceTab" point="org.protege.editor.core.application.WorkspaceTab">
		<label value="Example Tab"/>
		<class value="org.protege.editor.owl.ui.OWLWorkspaceViewsTab"/>
		<index value="X"/>
		<editorKitId value="OWLEditorKit"/>
		<defaultViewConfigFileName value="viewconfig-exampletab.xml"/>
   </extension>

```

These lines are conveying that id of this plugin is "ExampleWorkspaceTab", it is implementing extension point "org.protege.editor.core.application.WorkspaceTab" that is used for creating a new tab in protege. By line `<class value="org.protege.editor.owl.ui.OWLWorkspaceViewsTab"/>` it conveys where you can find source code of this extension. Other common extension points are `org.protege.editor.core.application.ViewComponent` for view component and `org.protege.editor.core.application.EditorKitMenuAction` for creating a new menu item. If you want to understand more about creating plugin look [here](https://github.com/protegeproject/protege-plugin-examples "Protege plugin examples") for example implementations and [here](http://protegewiki.stanford.edu/wiki/PluginAnatomy "Plugin Anatomy") for wiki provided by protege for plugin development.  

We created view components inside entity and class tabs. Fist take a look at modifications to xml files done by us:

#### plugin.xml

Updates plugin xml can be found [here](https://github.com/khageshpatel/repoProtege/blob/master/protege-master/org.protege.editor.owl/src/main/resources/plugin.xml "plugin.xml")

``` xml

    <extension id="OWLRelationList" point="org.protege.editor.core.application.ViewComponent">
        <label value="Relation"/>
        <class value="org.protege.editor.owl.ui.view.relation.OWLRelationViewComponent"/>
        <headerColor value="@org.protege.datatypecolor"/>
        <category value="@org.protege.datatypecategory"/>
        <navigates value="@org.protege.datatypecategory"/>
    </extension>

    <extension id="OWLRelatedList" point="org.protege.editor.core.application.ViewComponent">
        <label value="Related To"/>
        <class value="org.protege.editor.owl.ui.view.relation.OWLRelatedViewComponent"/>
        <headerColor value="@org.protege.classcolor"/>
        <category value="@org.protege.classcategory"/>
        <navigates value="@org.protege.classcategory"/>
    </extension>

    <extension id="OWLRelationCharacteristics" point="org.protege.editor.core.application.ViewComponent">
        <label value="Characteristics"/>
        <class value="org.protege.editor.owl.ui.view.relation.OWLRelationCharacteristicsViewComponent"/>
        <headerColor value="@org.protege.objectpropertycolor"/>
        <category value="@org.protege.objectpropertycategory"/>
    </extension>

```


Basically we declared three view components:

*OWLRelationList*
![Relation View Component](https://github.com/khageshpatel/repoProtege/blob/master/Docs/relation.PNG)

*OWLRelatedList*
![Related View Component](https://github.com/khageshpatel/repoProtege/blob/master/Docs/related.PNG)

*OWLRelationCharacteristics*
![Relation Characteristic](https://github.com/khageshpatel/repoProtege/blob/master/Docs/RelationCharacteristic.PNG)

We also declared where can you find our java implementation of those view component.

#### viewconfig-classestab.xml
This configuration file explains alignment of different views inside class tab of protege. Modified source code can be found [here](https://github.com/khageshpatel/repoProtege/blob/master/protege-master/org.protege.editor.owl/src/main/resources/viewconfig-classestab.xml "Config Class Tab"). Our modification are: 

``` xml

<Component label="Related To">
     <Property id="pluginId" value="org.protege.editor.owl.OWLRelatedList"/>
</Component>

```

Basically we are telling protege to include out OWLRelatedList view component in classes tab at a particular position.

#### viewconfig-entitiestab.xml
This configuration file explains alignment of different views inside entities tab of protege. Modified source code can be found [here](https://github.com/khageshpatel/repoProtege/blob/master/protege-master/org.protege.editor.owl/src/main/resources/viewconfig-entitiestab.xml "Config Entities Tab"). Our modification are: 

``` xml

<Component label="Relations">
      <Property id="pluginId" value="org.protege.editor.owl.OWLRelationList"/>
</Component>
```

Basically we are telling protege to include out OWLRelationList view component in entities tab at a particular position.

## Our views
Our main modification are included in folder `protege/org.protege.editor.owl/src/main/java/org/protege/editor/owl/ui/view/relation` we created this folder to create new views that will be used for UI supporting our proposed syntax. As you can see this folder contains java files mentioned in `plugin.xml` earlier. I will try to explain UI modification to the best of my ability. Protege uses java swing to create its UI so some basic knowledge on creating ui using swing will improve understanding of my modification. That being said lets see each of the ui component created by us:

### Relation List Component
This component create this UI:

![Relation View Component](https://github.com/khageshpatel/repoProtege/blob/master/Docs/relation.PNG)

We modified and created several files to support our UI. I will explain each of the files and I will explain each line in comment please read comments for more clear understanding.

#### OWLRelationViewComponent.java

This file implements entry point for our UI. This is pointed in plugin.xml so protege can load this view. Complete source code can be found [here](https://github.com/khageshpatel/repoProtege/blob/master/protege-master/org.protege.editor.owl/src/main/java/org/protege/editor/owl/ui/view/relation/OWLRelationViewComponent.java "OWL Relation View"). A view component in Protege is just some extension to view class of swing in java. 
