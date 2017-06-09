base.json is the configration file for scaffoldings. when you run ```damascus -init```, damascus creates the template of base.json file. This document explains each configration.

#### Root elements
These values are defined only once in base.json.

##### projectName
Project name. Damascus will create a folder based on this name. The name should be Camel case, "Todo", "Event", e.g.

##### Liferay Version
This is taken from the field of ```-v``` in ```damascus -init``` command. ```70``` means Liferay 7.0 / DXP. The default as of 2017 June is ```70```. This will be always the latest version in future when a new version of Liferay is released.

##### Applications
This field contains ```1...N``` numbers of application element, which represent each model of ```service.xml``` of Service. For more details of ```service.xml```, please see [SERVICE BUILDER](https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/service-builder)
