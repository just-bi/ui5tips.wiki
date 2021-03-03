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

But the use case I frequently encounter is that the tab should not be closeable in the first place. While suppressing the close action would ensure the tab is never closed but it would confuse and anger the user as the close button itself would still be there, only inviting them to perform an action that can never be fulfilled.

# Using the other Tab widget
One might suggest to use the [`sap.m.IconTabBar`](https://sapui5.hana.ondemand.com/#/api/sap.m.IconTabBar) widget instead of the `sap.m.TabContainer`. The `sap.m.IconTabBar` takes [`sap.m.IconTabFilter`](https://sapui5.hana.ondemand.com/#/api/sap.m.IconTabFilter)'s in its items collection, and these do not have a close button. 

Now, in some cases the `sap.m.IconTabBar`/`sap.m.IconTabFilter` may suit your needs and then you're fine. However I find that it has a number of other drawbacks (which I won't get into here). 

Besides, the `sap.m.IconTabBar` introduces a similar problem, but the other way around: whereas we cannot get rid of the close button in the `sap.m.TabContainer`, we cannot ever have a close button in the `sap.m.IconTabBar`. What we really want, is a property or something like that, which will let us control whether the tab will have a close button or not. 

# CSS to the rescue
Normally, one would have to extend a ui5 control to add a property, and attach some code so that setting the propery will have some influence on the behavior of the control. While that is probably possible (I haven't tried it for this case), it does seem like an extraordinary measure for such a humble request.

I found that a similar effect can be achieved with some custom CSS in combination with standard ui5 features. That's what this entire sample is about.
