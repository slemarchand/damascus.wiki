## Introduction
base.json is the configration file for scaffoldings. when you run ```damascus -init```, damascus creates the template of base.json file. This document explains each fiedl's configration.

There are still bunch of fields that aren't valid for configuration because they aren't implimented yet. Those fields are tagged *TBI* (To to implimented) in this document.

- - -

## Root elements
These values are defined only once in base.json.

##### projectName
Project name. Damascus will create a folder based on this name. The name should be Camel case, "Todo", "Event", e.g.

##### Liferay Version
This is taken from the field of ```-v``` in ```damascus -init``` command. ```70``` means Liferay 7.0 / DXP. The default as of 2017 June is ```70```. This will be always the latest version in future when a new version of Liferay is released.

##### Applications
This field contains ```1...N``` numbers of application element, which represent each model of ```service.xml``` of Service. For more details of ```service.xml```, please see [SERVICE BUILDER](https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/service-builder)

- - -

## Application element
As explained in Root element, application element represent a model of ```service.xml```. 

##### packageName
The package name of this application. This name must be unique in a base.json.

##### model
The model name of this application. It has to be camel case.

##### title
The title of this application. This field will be used in bnd.bnd file and *-web portlet title.

##### web (TBI)
When it's true, *-web project (portlet) will be created.

##### Asset element
Assets configurations. 

##### fieldsName (TBI)
##### fields
Each field in a model.
###### Long
* type : Field type
* primary : true if this field is primary key
* name : This field name. This will be also used a field name for service.xml
* title : Title of this field. This is used as a title for a list in a view.
* showFieldInView : (TBI) displayed in a view if it's true
* reqired : Reqired validation will be created if it's true
- - -
## Asset element
