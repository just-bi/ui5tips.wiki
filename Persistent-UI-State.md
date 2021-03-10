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

The application has the following features:
* A [Main page](https://github.com/just-bi/ui5tips/tree/main/uistate/components/mainpage) with a splitter [`sap.ui.layout.Splitter`](https://openui5.hana.ondemand.com/api/sap.ui.layout.Splitter)
* On the left, a [Sidebar](https://github.com/just-bi/ui5tips/tree/main/uistate/components/sidebar) with a [`sap.ui.table.Table`](https://openui5.hana.ondemand.com/api/sap.ui.table.Table) showing the Name and Country of a list of companies.
* On the right, a [Detail page](https://github.com/just-bi/ui5tips/tree/main/uistate/components/detailpage).

Users can choose a company in the sidebar and select it, and then the company will be shown in more detail in the Detail Page:
* In the top, there's a [`sap.m.Panel`](https://openui5.hana.ondemand.com/api/sap.m.Panel) which shows the Company Name as title. The Panel is [`expandable`](https://openui5.hana.ondemand.com/api/sap.m.Panel#methods/getExpandable) and [`expanded`](https://openui5.hana.ondemand.com/api/sap.m.Panel#methods/getExpanded) by default. Inside the panel we can see the company's phone number.
