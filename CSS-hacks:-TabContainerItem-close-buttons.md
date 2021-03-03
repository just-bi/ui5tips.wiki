The [`sap.m.TabContainer`](https://openui5.hana.ondemand.com/#/api/sap.m.TabContainer) provides a simple, no-nonsense widget to build a tabbed user interface (check out [the samples](https://openui5.hana.ondemand.com/entity/sap.m.TabContainer)).

Tabs can be added via [the items aggregation](https://openui5.hana.ondemand.com/api/sap.m.TabContainer#aggregations), which should contain a collection of [`sap.m.TabContainerItem`](https://openui5.hana.ondemand.com/#/api/sap.m.TabContainerItem)'s.

While this control generally suits my needs, it has one feature I find problematic: each tabs always has a close button, which appears as a little 'X' icon in the right side of the tab. If the user clicks it, it will actually 'close' the tab, that is: the respective `sap.m.TabContainerItem` will be removed from the TabContainer.

See the screenshot below to see what the default looks like (close buttons highligthed in red):![default sap.m.TabContainer with close buttons on each tab.](https://github.com/just-bi/ui5tips/blob/main/tabcontainer/images/DefaultTabContainer_closebutton.png?raw=true)

# Suppressing the close action
The openui5 samples show how you can suppress that behavior: you can write an event handler for [the `itemClose` event]( https://sapui5.hana.ondemand.com/#/api/sap.m.TabContainer%23events/itemClose), and then call [the `preventDefault()` method](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Event%23methods/preventDefault) on the event:

(In the view xml:)
```xml
<m:TabContainer itemClose="onTabContainerItemClose">
  <m:items>
    <m:TabContainerItem>
       ...
    </m:TabContainerItem>
    <m:TabContainerItem>
       ...
    </m:TabContainerItem>
  </m:items>
</m:TabContainer>
```
(In the controller javascript:)
```javascript

  onTabContainerItemClose: function(event){
    event.preventDefault();
  }
```

Obviously, it would be strange if we'd always prevent the tab from being closed: Suppressing the default action of closing the tab only makes sense in a context where the user is supposed to be able to close the tab at all, and in such a case this could be used to pop up a dialog to let the user choose if they really meant to close the tab or want to keep it open.

But the use case I frequently encounter is that the tab should not be closeable in the first place. While suppressing the close action would ensure the tab is never closed, it would confuse and anger the user, as the close button itself would still be there, inviting users to perform an action that can never be fulfilled.

# Using the other Tab widget
One might suggest to use the [`sap.m.IconTabBar`](https://sapui5.hana.ondemand.com/#/api/sap.m.IconTabBar) widget instead of the `sap.m.TabContainer`. The `sap.m.IconTabBar` takes [`sap.m.IconTabFilter`](https://sapui5.hana.ondemand.com/#/api/sap.m.IconTabFilter)'s in its items collection, and these do not have a close button. 

Now, in some cases the `sap.m.IconTabBar`/`sap.m.IconTabFilter` may suit your needs and then you're fine. However I find that it has a number of other drawbacks (which I won't get into here). 

Besides, the `sap.m.IconTabBar` introduces a similar problem, but the other way around: whereas we cannot get rid of the close button in the `sap.m.TabContainer`, we cannot ever have a close button in the `sap.m.IconTabBar`. What we really want, is a property or something like that, which will let us control whether the tab will have a close button or not. 

# CSS to the rescue
In the previous section we argued that we'd really like to be able to control for each individual tab whether they have a close action at all, for example, by setting a property. 

To add a property one would normally have to extend a ui5 control, and attach some code so that the property setting can somehow influence the behavior of the control - in this case, control whether or not the close button will be displayed. While this is probably possible (I haven't tried it for this case), it does seem like an extraordinary measure for such a humble request.

I found that a similar effect can be achieved by [applying some custom CSS](https://sapui5.hana.ondemand.com/1.32.7/docs/guide/723f4b2334e344c08269159797f6f796.html) in combination with standard ui5 features. That's what this entire sample is about.

With this tip you can:
* hide all close buttons for an entire `sap.m.TabContainer`
* hide the close button on an individual `sap.m.TabContainerItem`
* show the close button on an individual `sap.m.TabContainerItem` in case the close buttons are hidden by default on the `sap.m.TabContainer`

All this functionality requires the inclusion of some css. In the sample this is all isolated in a single [`ui5-customization.css` file](https://github.com/just-bi/ui5tips/blob/main/tabcontainer/css/ui5-customization.css), which is included into the application by [declaring it the manifest.json](https://sapui5.hana.ondemand.com/1.32.7/docs/guide/723f4b2334e344c08269159797f6f796.html).

## Hiding all close buttons
To hide all the close buttons for all `sap.m.TabContainerItem` in the items collection of a particular `sap.m.TabContainer`, simply add the `noCloseButtons` style class:
```xml
<m:TabContainer 
  class="noCloseButtons" 
>
  <m:items>
    <!-- note: close button will be hidden by default for each m:TabContainerItem -->
    ...
  </m:items>
</m:TabContainer>
```
The `noCloseButtons` class is defined like this in the `ui5-customization.css` file: 
```css
div.sapMTabContainer.noCloseButtons > .sapMTabStripContainer > .sapMTabStrip > .sapMTSTabsContainer > .sapMTSTabs > .sapMTabStripItem > .sapMTSItemCloseBtnCnt {
  visibility: hidden;  
}
```
In the sample application, you can see this behavior in action in the [App.view.xml](https://github.com/just-bi/ui5tips/blob/main/tabcontainer/components/app/App.view.xml). This contains the code for the outermost tabcontainer.

A screenshot is shown below and as you can see both tabs ("Hide individually" and "Show individually") do not have a close button:![Hiding the close buttons on a sap.m.TabContainer by applying the noCloseButtons css class.](https://github.com/just-bi/ui5tips/blob/main/tabcontainer/images/TabContainer_noCloseButtons.png?raw=true)
## Hiding an individual close button
## Showing an individual close button
