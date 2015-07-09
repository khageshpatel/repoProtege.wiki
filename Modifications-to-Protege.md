In this section I will explain modifications to Protege. First lets see at directory structure of protege:

* `protege/org.protege.common` Contains some common source code used by other applications. We don't need to modify it.
* `protege/org.protege.editor.core.application` Contains source code for core application. It provides all necessary functionality like supporting new plugin, providing apis to external plugins and interacting with OWLAPI. 
* `protege/org.protege.editor.owl` All UI for editing ontology objects like introducing new classes and etc are provided by this API.

There are excellent sources in web to understand how to create plugin for protege. My explanation will be no where near them but I will try to explain as much as I can. 
There are various kinds of extension points provided by Protege to allow plugins to extend functionality of protege. For example take a look at:

``` xml

   <extension id="ExampleWorkspaceTab" point="org.protege.editor.core.application.WorkspaceTab">
		<label value="Example Tab"/>
		<class value="org.protege.editor.owl.ui.OWLWorkspaceViewsTab"/>
		<index value="X"/>
		<editorKitId value="OWLEditorKit"/>
		<defaultViewConfigFileName value="viewconfig-exampletab.xml"/>
   </extension>

```