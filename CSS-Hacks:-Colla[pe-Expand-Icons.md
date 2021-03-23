UI5 offers a couple of widgets that can expand and collapse. To do that, these controls render a button with an icon that indicates the current state:

* When collapsed, the icon is the [standard ui5 navigation-right-arrow icon](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-right-arrow)
* When expanded, it's the [standard ui5 navigation-down-arrow](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-down-arrow)



# UI5 exandable/collapsible Controls

First, lets take a look at the standard UI5 controls.

## Panel
The [`sap.m.Panel`](https://openui5.hana.ondemand.com/api/sap.m.Panel) has an [`expandable` property](https://openui5.hana.ondemand.com/api/sap.m.Panel#controlProperties). If `true` the Panel renders a button which the user can use to hide and show the contents of the panel. A screenshot is shown below:

![An expandable sap.m.Panel](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20Panel.png?raw=true)
This screenshot is taken from the [ui5 Panel sample](https://openui5.hana.ondemand.com/entity/sap.m.Panel/sample/sap.m.sample.PanelExpanded)

## Tree
The [`sap.m.Tree`](https://openui5.hana.ondemand.com/api/sap.m.Tree) is a classical way of presenting hierarchically organized items like a folder structure. A screenshot is shown below:

![A sap.m.Tree control](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20Tree.png?raw=true)
This screenshot is taken from the [ui5 Tree sample](https://openui5.hana.ondemand.com/entity/sap.m.Tree/sample/sap.m.sample.Tree)

## TreeTable
The [`sap.ui.table.TreeTable`](https://openui5.hana.ondemand.com/api/sap.ui.table.TreeTable) is just like a regular data grid table ([]()) provides a hierarchical organization but for a list of rows in a table. A screenshot is shown below:

![A sap.ui.table.TreeTable](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20TreeTable.png?raw=true)
This screenshot is taken from the [ui5 TreeTable sample](https://openui5.hana.ondemand.com/entity/sap.ui.table.TreeTable/sample/sap.ui.table.sample.TreeTable.JSONTreeBinding)
