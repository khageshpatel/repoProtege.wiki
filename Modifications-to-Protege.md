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