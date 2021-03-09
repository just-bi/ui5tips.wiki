In this ui5tip, we'll take a look at integrating ui5's [`sap.ui.model.json.JSONModel`](https://openui5.hana.ondemand.com/#/api/sap.ui.model.json.JSONModel) with [`sap.ui.util.Storage` utility](https://openui5.hana.ondemand.com/api/module:sap/ui/util/Storage). 

Our immediate use case for this was to allow easy and transparent persistence of UI State, which [has its own dedicated tip](https://github.com/just-bi/ui5tips/wiki/Persistent-UI-State). In this tip, we describe how the actual persistence is implemented.

# Sample application: a Shopping List
To illustrate just the storage model, we developed a tiny Shopping List application. You can run it yourself by downloading the contents of the [`localstoragemodel` folder](https://github.com/just-bi/ui5tips/tree/main/localstoragejsonmodel) and exposing them with your webserver.

This is what the application looks like:

![Screenshot of the Shopping List sample application to illustrate the local storage model.](https://github.com/just-bi/ui5tips/blob/main/localstoragejsonmodel/images/screenshot.png?raw=true)

Features include:
* A Products list (left), and a Shopping list (right). Users can browse the Products list and see name and price. The Products list has a row action button with a shopping cart icon. If the product is already on the shopping list, the shopping cart appears full. Hitting the row action button will add the product to the Shopping List.
* In the Shopping List, users see the product name, item price, quantity, and item total. The items in the shopping list also have a row action to remove the item from the shopping list.
* The Shopping List also has a toolbar with some buttons that control the Shopping List Data:
  * The Save button will save the current contents of the shopping list to the local storage
  * The Undo button will restore the current contents of the shopping list with whatever data was stored in the local storage
  * The Submit button represents the action of actually placing an order for the shopping list. It will also clear the shopping list and save.
  * The Clear button will empty the current contents of the shopping list, but without saving the state to the local storage.

To test the application, try the following sequence of actions:
1. Open the application. Initially, the Shopping list should be empty.
2. In the Products list, add a Product to the shopping list by hitting the shopping cart button. The item should be added to the Shopping list.
3. Refresh the browser window. When the application reloads, you'll notice that the shopping list is empty - that's expected, since you didn't save the shopping list. 
4. Now, repeat step 2 and add some products to the shopping list. Hit the Save button.
5. Refresh the Browser again. Now, when the application reloads, the products you added in step 4. should re-appear automatically in the list.

This demonstrates that the application is capable of persisting the saved shopping list data. Instead of refreshing the window, you can also try to completely close the browser, or even reboot your machine. But when you revisit the application - with the same browser - then you'll notice that the data will still appear.

In addition to the persistence the application also provides a simple, one level undo action. Whenever you make a modification to the list, either by adding a new item, removing an item, or modifying the quantity of an item, both the Save and the Undo button will become enabled. We already demonstrated the Save button action. Hitting the Undo action button will restore the contents of the shopping list with whatever was available in the Storage, restoring the contents of the list to the previously saved state.

In the remainder of this tip we will discuss how these features were build by combinding two classes in the ui5 framework - the `sap.ui.util.Storage` utility and the `sap.ui.model.json.JSONModel`.
 
# `sap.ui.util.Storage` utility

The [`sap.ui.util.Storage` utility](https://openui5.hana.ondemand.com/api/module:sap/ui/util/Storage) offers a ui5 api to access the Browser's standard HTML5 [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API). It's a pretty basic, no-nonsense wrapper for managing modest amounts of data based on key/value access.

Of course, you can use the `sap.ui.util.Storage` utility directly and code your own logic to control exactly when you want to retrieve and store some data.

# UI5 models and Data Binding
While there is nothing against using `sap.ui.util.Storage` directly, we envisioned something that also works when using [models and data binding](https://openui5.hana.ondemand.com/topic/e5310932a71f42daa41f3a6143efca9c). This may need a little bit of explanation

## UI5 Data Binding
There is no shame (I think) in not immediately embracing ui5's data binding. There are a number of areas that can be somewhat complex and unintuitive at first. But by using it more and more often, you start experiencing the benefits, and - just as important -, learn about the limitations. 

Now, this post is not an in-depth article on ui5 databinding. It's just that, at some point, you learn to use it in such a way that it becomes one of the most important factors in how you design ui5 applications, as well as the way different parts of the application communicate with each other.

So, we consider using ui5 models and data binding as a given. And if you find you have a need for the kind of client-side persistence capabilities offered by the Web Storage API, then you are probably not interested in that as an isolated way of storing some bits of data. Instead, you're going to want to have a normal, regular ui5 model that incorporates these persistence features.

# A `sap.ui.model.json.JSONModel` backed by `sap.ui.util.Storage`

We decided to take the `sap.ui.model.json.JSONModel` as a base, and extend it to add a few methods that allow the model's data to be stored and retrieved from `sap.ui.util.Storage`. 

The reason for this approach is to allow our model exactly the same as the standard ui5 `sap.ui.model.json.JSONModel`. This means that in particular, all behavior with regards to databinding will be exactly as with the `sap.ui.model.json.JSONModel`. 

In theory, it would also be possible to extend the abstract [`sap.ui.model.ClientModel`](https://openui5.hana.ondemand.com/api/sap.ui.model.ClientModel), but it turns out that implementing reliable databinding is not as easy as it seems. Or I should say, I took a naive shot at doing that, and failed. While it might be very instructive to try it in earnest, I decided that at this point I am more interested in having a working solution than to learn all the ui5 internals required to succesfully implement databinding.

The result is the [`LocalStorageJSONModel`](https://github.com/just-bi/ui5tips/blob/main/localstoragejsonmodel/utils/LocalStorageJSONModel.js).

## Instantiating the `LocalStorageJSONModel` directly

You can simply import the `LocalStorageJSONModel` in your ui5 classes, (for example, in a controller), and call its constructor to create an instance:

```javascript
sap.ui.define([
  "sap/ui/core/mvc/Controller",
  "ui5tips/utils/LocalStorageJSONModel"
], 
function(
  Controller,
  LocalStorageJSONModel
){
  "use strict";  
  var controller = Controller.extend("ui5tips.components.app.App", {
    onInit: function(){
      var localStorageModel = new LocalStorageJSONModel({
        "autoSaveTimeout": -1,
        "storagePrefix": "myApp",
        "template": {
          ...data...
        }
      });
      this.getView().setModel(localStorageModel, 'localStorageModel');
    }
  });
  return controller;
});
```
The first argument to the `LocalStorageJSONModel` constructor should be a configuration object with the following properties:
* `int autoSaveTimeout`: (optional) an integer specifying the number of milliseconds to wait after the last change to the model before automatically saving the model's data to the persistent storage. If this is `0` or less, data is not automatically persisted.
* `string storagePrefix`: (optional) a string that is used to prefix the key under which the models data will be stored in storage. The 
[`sap.ui.util.Storage` constructor](https://openui5.hana.ondemand.com/api/module:sap/ui/util/Storage#constructor) takes a storagePrefix, and the `LocalStorageJSONModel` takes its own class name for that. But if you have several of these models in one application, you can keep them apart by specifying a specific `storagePrefix` here.
* `object template`: (optional) an object that will be used as template data for the model. 

We will discuss the effect of these options in more detail in the remainder of this tip.

## Instantiating the `LocalStorageJSONModel` from the `manifest.json`

The sample app does 
