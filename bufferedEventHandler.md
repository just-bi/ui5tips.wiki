Standard UI5 event handling will usually go a long way. Yet sometimes, certain user actions can cause ui5 objects to generate a lot of events within a small period of time. 

A very common scenario is doing a search in response to the liveChange event: rather than firing a query to the backend for each and every keystroke, it makes more sense to buffer these events, and react to only the last one, after some small timeout. 

The bufferedEventHandler utility helps you to do just that, in a generic and reusable way.

# The BufferedEventHandler sample app
The bufferedEventHandler sample app consists of a single page showing mockup company data in a [`sap.ui.table.Table`](https://openui5.hana.ondemand.com/#/api/sap.ui.table.Table). A screenshot is shown below:

![Screenshot of the BufferedEventHandler sample app.](https://github.com/just-bi/ui5tips/blob/main/bufferedeventhandler/images/BufferedEventHandlerApp-schreenshot.png?raw=true)

At the top left of the grid, there's a [`sap.m.SearchField`](https://openui5.hana.ondemand.com/#/api/sap.m.SearchField) labeled "Search in Name". The user can type some search term into the searchfield, and the grid will automatically refresh and show only the rows for which the CompanyName has a case-insensitive match with the entered search term.

While the search happens automatically, it does not happen immediately at every keystroke. Rather, about a second after the user stops typing, the data grid is filtered.

At the top right of the grid, there's a [`sap.m.ProgressIndicator`](https://openui5.hana.ondemand.com/#/api/sap.m.ProgressIndicator) labeled "Event buffer Timeout". The progress indicator reflects how much time has passed since the last keystroke. When the progress indicator reaches a 100%, the filter action is executed.