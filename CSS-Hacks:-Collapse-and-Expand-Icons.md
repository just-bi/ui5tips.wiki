UI5 offers a couple of widgets that can expand and collapse. To do that, these controls render a button with an icon that indicates the current state, and which the user can click to toggle the state.

The standard icons that UI5 renders for the expand/collapse button are navigation arrows, which some of our users disliked. In this tip, you'll learn how you can replace them with more appropriate icons using only a few lines of CSS. No javascript code is involved.

If you want to check out this tip yourself, download the app from the [`expandcollapse` directory](https://github.com/just-bi/ui5tips/tree/main/expandcollapse) and expose it to your webserver. You can then navigate to [`index.html`](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/index.html) to see the sample app in effect.

# UI5 exandable/collapsible Controls

First, lets take a look at the standard UI5 controls.

## Panel
The [`sap.m.Panel`](https://openui5.hana.ondemand.com/api/sap.m.Panel) has an [`expandable` property](https://openui5.hana.ondemand.com/api/sap.m.Panel#controlProperties). If `true` the Panel renders a button which the user can use to hide and show the contents of the panel. A screenshot is shown below:

![An expandable sap.m.Panel](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20Panel.png?raw=true)

(This screenshot is taken from the [ui5 Panel sample](https://openui5.hana.ondemand.com/entity/sap.m.Panel/sample/sap.m.sample.PanelExpanded))

## Tree
The [`sap.m.Tree`](https://openui5.hana.ondemand.com/api/sap.m.Tree) is a classical way of presenting hierarchically organized items like a folder structure. A screenshot is shown below:

![A sap.m.Tree control](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20Tree.png?raw=true)

(This screenshot is taken from the [ui5 Tree sample](https://openui5.hana.ondemand.com/entity/sap.m.Tree/sample/sap.m.sample.Tree))

## TreeTable
The [`sap.ui.table.TreeTable`](https://openui5.hana.ondemand.com/api/sap.ui.table.TreeTable) is just like a regular data grid table ([]()) provides a hierarchical organization but for a list of rows in a table. A screenshot is shown below:

![A sap.ui.table.TreeTable](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/UI5%20Sample%20-%20TreeTable.png?raw=true)

(This screenshot is taken from the [ui5 TreeTable sample](https://openui5.hana.ondemand.com/entity/sap.ui.table.TreeTable/sample/sap.ui.table.sample.TreeTable.JSONTreeBinding))

# A look at the icons
Let's take a look at the standard icons that UI5 renders for the expand/collapse button:

* When collapsed, the icon is the [navigation-right-arrow icon](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-right-arrow) icon. This is what it looks like: 

![UI5 Right arrow icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/right-arrow.png?raw=true)

* When expanded, it's the [navigation-down-arrow](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-down-arrow) icon. This is what it looks like: 

![UI5 Down arrow icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/down-arrow.png?raw=true)

# Propsed Icons

While I don't really have a problem with these icons, some of our users had a problem recognizing the collapse/expand functionality for Panels. We looked a bit around in [the UI5 Icon explorer](https://openui5.hana.ondemand.com/test-resources/sap/m/demokit/iconExplorer/webapp/index.html) and decided we'd rather use these icons instead: 

* [expand](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=expand&search=expand) 

![UI5 Expand icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/expand.png?raw=true)

and 

* [collapse](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=expand&search=collapse) icons instead. 

![UI5 Expand icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/collapse.png?raw=true)

Going by their name, it's a bit of a mystery to me why they weren't used by UI5 in the first place. But anway, now we have this tip to explain how you can change them.

# CSS to change the icons

You cannot write a single

## Changing the `sap.ui.table.TreeTable` icons

## Changing the `sap.m.Tree` icons

## Changing the `sap.m.Panel` icons