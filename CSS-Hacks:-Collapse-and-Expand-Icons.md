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

* When collapsed, the icon is the [navigation-right-arrow](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-right-arrow) icon. This is what it looks like: 

![UI5 Right arrow icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/right-arrow.png?raw=true)

* When expanded, it's the [navigation-down-arrow](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-down-arrow) icon. This is what it looks like: 

![UI5 Down arrow icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/down-arrow.png?raw=true)

# Propsed Icons

While I don't really have a problem with these icons, some of our users had a problem recognizing the collapse/expand functionality for Panels. We looked a bit around in [the UI5 Icon explorer](https://openui5.hana.ondemand.com/test-resources/sap/m/demokit/iconExplorer/webapp/index.html) and decided we'd rather use these icons instead: 

* [expand](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=expand&search=expand) 

![UI5 Expand icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/expand.png?raw=true)

* [collapse](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=expand&search=collapse) 

![UI5 Expand icon](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/collapse.png?raw=true)

Going by their name, it's a bit of a mystery to me why they weren't used by UI5 in the first place. But anway, now we have this tip to explain how you can change them.

# CSS to change the icons

We prepared a separate CSS file for each of the aforementioned UI5 controls, and included them into the app via the [`manifest.json`](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/manifest.json):

```javascript
"resources": {
  "css": [
    { "uri": "css/ui5-customization-m.Panel.css" },
    { "uri": "css/ui5-customization-m.TabContainer.css" },
    { "uri": "css/ui5-customization-m.Tree.css" },
    { "uri": "css/ui5-customization-ui.tree.TreeTable.css" }
  ]
}
```

## How UI renders icons
Before we discuss how to apply the css to change the icons, it's useful to understand how UI5 icon rendering works. 

In general, UI5 uses icon fonts. The UI5 framework loads a `library.css` stylesheet, which has a `@font-face` rule like this: 

```css
@font-face {
    font-family: "SAP-icons";
    src: url('../base/fonts/SAP-icons.woff2') format('woff2'),
         url('../base/fonts/SAP-icons.woff') format('woff'),
         url('../base/fonts/SAP-icons.ttf') format('truetype'),
         local('SAP-icons');
    font-weight: normal;
    font-style: normal
}
```
This binds the name `SAP-icons` to the font resource, and will ensure that whenever a HTML element is assigned the `font-family: "SAP-icons"` css property, it will render whatever text it contains with glyphs from that font. 

Now, when using the UI5 javascript API, you don't actually ever have to deal with these details at this level. Rather, if you ever need to assign an icon explicitly, for example, when using a [`sap.ui.core.Icon`](https://openui5.hana.ondemand.com/api/sap.ui.core.Icon) control, you can assign a custom icon uri using the sap-icon protocol, which maps more or less reasonable icon names to the glyph that depicts the desired icon. (You can read more about the sap-icon uri protocol in [the Icon topic of the SAP UI5 walkthrough](https://sapui5.hana.ondemand.com/#/topic/776f7352807e4f82b18176c8fbdc0c56))

Apart from these explicitly assigned icons, the renderer classes of various UI5 controls will write out the required HTML code for the icons that just happen to be fixed to it. Let's call these structural icons. For example, there is no property that allows you to change the icon that a `sap.m.Panel` uses for its exapand/collapse button - that's just part of how the Panel happens to be coded - it's part of its structure.

As we will see in the following sections, the `font-family` is just the underlying medium that allows the UI5 framework to render icons. The details of how a particular control renderer renders its structural icons can still vary a bit, and we'll need to figure out how a particular control renders its icons before we can change them.

## Changing the `sap.ui.table.TreeTable` icons

The `sap.ui.table.TreeTable` renderer takes a straightforward approach to rendering icons.

Changing the icons for the [`sap.ui.table.TreeTable`](https://openui5.hana.ondemand.com/api/sap.ui.table.TreeTable) is most straightforward. If you open one of the [standard UI5 TreeTable samples](https://openui5.hana.ondemand.com/entity/sap.ui.table.TreeTable/sample/sap.ui.table.sample.TreeTable.JSONTreeBinding), and right click the expand/collapse icon to inspect it (for example, with the Chrome developer tools), then you might see something like this:

![Inspecting the sap.ui.table.TreeTable expand/collapse icon with chrome developer tools](https://github.com/just-bi/ui5tips/blob/main/expandcollapse/images/TreeTableIconStandard.png?raw=true)

The renderer has written a `<span>` element with a `sapUiTableTreeIcon` class:

```html
<span 
  class="sapUiTableTreeIcon sapUiTableTreeIconNodeClosed" 
  title="Expand Node" 
  role="button" 
  aria-expanded="false"
></span>
```

The span does not actually contain any text - rather a css [`::before` pseudo class](https://developer.mozilla.org/en-US/docs/Web/CSS/::before) is used for that. This is also used to bind it to the `"SAP-icons"` font, using the `font-family` property - this ensures that element will render glyphs from the icon font:

```css
.sapUiTableGroupIcon::before, .sapUiTableTreeIcon::before {
    font-family: "SAP-icons";
    font-size: .75rem;
    color: #0854a0;
}
``` 

The actual text content that determines the icon is controlled through another rule, using another css class, which uses [the css `content` property](https://developer.mozilla.org/en-US/docs/Web/CSS/content) to write out the character that renders the appropriate icon from the font. 

When collapsed, its:
```css
.sapUiTableTreeIcon.sapUiTableTreeIconNodeClosed::before {
    content: '\e066';
}
```
(You may recall that `\e066` is the character that corresponds to the [navigation-right-arrow icon](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-right-arrow).)

When expanded, its:
```css
.sapUiTableTreeIcon.sapUiTableTreeIconNodeOpen::before {
    content: '\e1e2';
}
```
(You may recall that `\e1e2` is the character that corresponds to the [navigation-down-arrow icon](https://sapui5.hana.ondemand.com/sdk/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/?tab=grid&icon=navigation-down-arrow).)

## Changing the `sap.m.Tree` icons

## Changing the `sap.m.Panel` icons