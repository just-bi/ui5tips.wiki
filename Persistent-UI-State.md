This tip provides a way to centrally manage UI state, and to persist it - automatically and without requiring intrusive custom code sprinkled through your apps.

# The UI State
Many ui5 controls and widgets allow some aspect of their appearance or behavior to be changed by the user. For example, a panel may be collapsed or expanded, a tab may be selected, columns width in a data grid may be adjused, and so on. We call all this the ui state. 

When the user restarts the app, normally, the ui state is reset: properties that were explicitly set are reinitialized to that value, and properties that were not explicitly assigned will get assigned some default, which may either be a constant or some calculated value, depending on how the component is coded.

A reset of the ui state may not always be desirable. For example, if the user has to go through multiple clicks and selections before they arrive at a certain item inside the application that interests them, then it will be frustrating if they have to repeat the sequence the next time they open the application. Fortunately, for these use cases, UI5 offers [routing and navigation](https://sapui5.hana.ondemand.com/#/topic/e5200ee755f344c8aef8efcbab3308fb), which lets the user find content inside the application by navigation to a particular url.

However, not all ui state is about navigation. For example, the user may collapse a panel to get a bit more screen real estate, or resize the width of a column in a data grid, or toggle the state of a checkbox that controls some application-wide setting. These cases are clearly not navigational in nature, but have to do with layout and presentation. It would be confusing for the user to control this by visiting a particular url. Rather, we'd like the application to be able to retain the ui state exactly as the user left it.

In this tip we will explain a way to achieve this, and in a way that does not require any specific application code. It can all 

# Sample Application
The sample application for this tip is in the [`uistate`](https://github.com/just-bi/ui5tips/tree/main/uistate). Simply expose the contents of the directory with your webserver and use your browser to navigate to `index.html`. A screenshot is shown below:

![Screenshot of the UI State App](https://github.com/just-bi/ui5tips/blob/main/uistate/images/screenshot.png?raw=true)

## Sample Application Features
The application has the following features:
* A [Main page](https://github.com/just-bi/ui5tips/tree/main/uistate/components/mainpage) with a splitter [`sap.ui.layout.Splitter`](https://openui5.hana.ondemand.com/api/sap.ui.layout.Splitter)
* On the left, a [Sidebar](https://github.com/just-bi/ui5tips/tree/main/uistate/components/sidebar) with a [`sap.ui.table.Table`](https://openui5.hana.ondemand.com/api/sap.ui.table.Table) showing the Name and Country of a list of companies.
* On the right, a [Detail page](https://github.com/just-bi/ui5tips/tree/main/uistate/components/detailpage).

Users can choose a company in the sidebar and select it, and then the company will be shown in more detail in the Detail Page.

The Detail Page has some features of its own:
* In the top, there's a [`sap.m.Panel`](https://openui5.hana.ondemand.com/api/sap.m.Panel) which shows the Company Name as title. The Panel is [`expandable`](https://openui5.hana.ondemand.com/api/sap.m.Panel#methods/getExpandable) and [`expanded`](https://openui5.hana.ondemand.com/api/sap.m.Panel#methods/getExpanded) by default. Inside the panel we can see the company's phone number.
Below the Panel, there's an [`sap.m.IconTabBar`](https://openui5.hana.ondemand.com/api/sap.m.IconTabBar) with 2 tabs:
* [Details](https://github.com/just-bi/ui5tips/blob/main/uistate/components/detailpage/DetailsIconTabFilter.fragment.xml), which shows the address of the currently selected company. This tab is also selected by default.
* [Departments](https://github.com/just-bi/ui5tips/blob/main/uistate/components/detailpage/DepartmentsIconTabFilter.fragment.xml), which shows the departments of the selected company.

## Sample Application Demo
To test the application, try the following sequence of actions:
1. Use the browser to navigate to the index.html page. The sidebar should show the list op Companies, but no company will be selected yet. You can click any row in the sidebar to select a company, and if you do its details will be shown in the detailpage. For the demonstration it doesn't matter if you select one or not.
2. In the sidebar, the Name column is not wide enough to show the full company name `Euismod Ac Fermentum Corp.`. Adjust the width of the column by dragging the right end of its header to the right until the full company name is visible.
3. Also in the sidebar, the Country column is not wide enough to show the full name of the country `Congo, the Democratic Republic of the`. Adjust of that column too so the full name is visible.
4. After adjusting the column width in step 2. and 3., the sidebar will now have a horizontal scrollbar at the bottom, as the data grid is now wider than the position of the splitter grip. Drag the Splitter grip to the right so both columns of the sidebar are visible and the sidebar's horizontal scrollbar disappears again.
5. The Panel is expaned and the company's phone number is visible inside the panel. Click the button to left of the panel header title to collapse it. 
6. The Details tab is selected by default. Click the Departments tab instead.

After all these actions, the application should now look something more like this:

![Application after changing the UI State](https://github.com/just-bi/ui5tips/blob/main/uistate/images/screenshot-uistate-changed.png?raw=true)

If you now refresh the browser window (or even close the browser alltogether) and then revisit the application, you will notice that the selection is lost. However, the column widths, the position of the splitter grip, the collapsed state of the panel and the selected tab have all been preserved.

(You can restore the UI to the original state by pressing the Undo button in the top of the main page.)

# Using the [`LocalStorageJSONModel`] to manage UI State
The UI State behavior is the result of binding all the relevant properties of the UI to a [`LocalStorageJSONModel`](https://github.com/just-bi/ui5tips/wiki/LocalStorageJSONModel). 

The model is declared in sample application's the ['manifest.json'](https://github.com/just-bi/ui5tips/blob/main/uistate/manifest.json), so it's instantiated automatically as the application starts, and becomes available throughout the application as `uistate`.
```json
  "uistate": {
    "type": "ui5tips.utils.LocalStorageJSONModel",
    "dataSource": "uistateTemplate"
  }
```
The model is initialized with the `uistateTemplate` data source:
```json
  "uistateTemplate": {
    "uri": "data/uistateTemplate.json",
    "type": "JSON"
  }
```
The datasource grabs its date from [`data/uistateTemplate.json`](https://github.com/just-bi/ui5tips/blob/main/uistate/data/uistateTemplate.json):
```json
{
  "autoSaveTimeout": 1000,
  "storagePrefix": "uistate",
  "template": {
    "appSettings": {
      "sidebar": {
        "splitterSize": "431px",
        "columns": {
          "name": {
            "width": "190px"
          },
          "country": {
            "width": "190px"
          }
        }
      },
      "detailpage": {
        "panel": {
          "expanded": true
        },
        "tabContainer": {
          "selectedTab": "details" 
        }
      }
    }
  }
}
```
The options for the `LocalStorageJSONModel` are described in [the `LocalStorageJSONModel` wiki page](https://github.com/just-bi/ui5tips/wiki/LocalStorageJSONModel#instantiating-the-localstoragejsonmodel-from-the-manifestjson).

For the sample app, the `autoSaveTimeout` is relevant - for this example, the value is assigned `1000` and this means that if the state of the model is changed, there will be a `1000` ms (1 second) waiting period after which the data from the model is persisted in the Browser's local storage.

The template represents the default initial state of the UI. Please refer to the [the `LocalStorageJSONModel` wiki page](https://github.com/just-bi/ui5tips/wiki/LocalStorageJSONModel#template-and-model-initialization) for a detailed discussion of the template and model initialization.

