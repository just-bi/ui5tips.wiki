In this ui5tip, we'll take a look at integrating ui5's [`sap.ui.model.json.JSONModel`](https://openui5.hana.ondemand.com/#/api/sap.ui.model.json.JSONModel) with [`sap.ui.util.Storage` utility](https://openui5.hana.ondemand.com/api/module:sap/ui/util/Storage). 

Our immediate use case for this was to allow easy and transparent [persistence of UI State](https://github.com/just-bi/ui5tips/wiki/Persistent-UI-State). In this tip we focus just on integrating Browser storage capabilities.

# `sap.ui.util.Storage` utility

The [`sap.ui.util.Storage` utility](https://openui5.hana.ondemand.com/api/module:sap/ui/util/Storage) offers a ui5 api to access the Browser's standard HTML5 [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API). It's a pretty basic, no-nonsense wrapper for managing modest amounts of data based on key/value access.

Of course, you can use the `sap.ui.util.Storage` utility directly and code your own logic to control exactly when you want to retrieve and store some data. While there is nothing against that approach, we envisioned something that also works when using [models and data binding](https://openui5.hana.ondemand.com/topic/e5310932a71f42daa41f3a6143efca9c). 

# Data Binding

There is no shame (I think) in not immediately embracing ui5's data binding. There are a number of areas that can be somewhat complex and unintuitive at first. But by using it more and more often, you start experiencing the benefits, and - just as important -, learn about the limitations. 

Now, this post is not an in-depth article on ui5 databinding. My point is simply that at some point, you learn to use it in such a way that it becomes one of the most important factors in how you design ui5 applications, as well as the way different parts of the application communicate with each other.

So at some point, your applications are already making heavy use of databinding. If you then want to use the Browser storage features, you're going to want to integrate it somehow with the databinding framework, obviously without having to modify you code.

# A `sap.ui.model.json.JSONModel` backed by `sap.ui.util.Storage`

We decided to take the `sap.ui.model.json.JSONModel` as a base, and extend it to add a few methods that allow the model's data to be stored and retrieved from `sap.ui.util.Storage`. The result is the [`LocalStorageJSONModel`](https://github.com/just-bi/ui5tips/blob/main/localstoragejsonmodel/utils/LocalStorageJSONModel.js)

Saving the model's data to Storage, or retrieving it from Storage  can be invoked explicitly by calling the `saveToStorage()` and `loadFromStorage()` methods respectively.