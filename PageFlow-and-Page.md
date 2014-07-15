A typical application is build up from a number of pages.  It is normal that one page will call another page etc and that is handled by the page flow.

The **PageFlow** widget is a container widget that contains all of the pages that are necessary for the page flow.  It handles the page transitions from one page to the other etc.

An application typically only has one page flow, but it is possible to have more than one page flow where necessary.  For example on a tablet application it might be decided to split the screen into two separate sections: one section being one page flow, and the other section being another page flow.

It is not necessary for a PageFlow to completely fill the screen.  So the page flow can be considered a section of a screen like a fragment.  The difference being that the pageflow contains pages.   

Page flows are important to Swanc they get they have their own XML file. 

Let us have a look at a pageflow.xml file example for an application with 2 pages.  Page1 and Page2, the pageflow.xml file is:

```
<?xml version="1.0" encoding="UTF-8"?>
<PageFlows>
    <PageFlow>
        <PreLoad>True</PreLoad>  
        <Id>MainPageFlow</Id>
        <Class>PageFlow</Class>
        <X>0</X>
        <Y>0</Y>
        <W>100%</W>
        <H>100%</H>
        <StartPage>Page1</StartPage>
        <Widgets>
            <Widget>
                <Include>page1.xml</Include>
            </Widget>
            <Widget>
                <Include>page2.xml</Include>
            </Widget>
        </Widgets>
        <TransformationName>PAGE_FLOW_RIGHT</TransformationName>
    </PageFlow>
</PageFlows>
```

As can be seen the pageflow is defined in the `<PageFlow>` tag, and it is possible to define more than one pageflow in this file.

The `<PreLoad>` tag specifies if the pageflow is loaded when the application is first opened, or if it is only loaded when required.
The `<Id>` tag specifies the id of this pageflow, and the class tag specifies the “PageFlow” class.   This may be a different pageflow class that was defined in the common.xml file.

The `<X>`, `<Y>`, `<W>` and `<H>` tags specify its position and size relative to its parent the screen widget.

The `<StartPage>` tag contains the `<Id>` of the page that will be the first page of this pageflow.  It will automatically open to this page.  This page must be specified within the <Widgets> tag.

The `<Widgets>` tag specifies all of the pages that are part of this pageflow.  Each page widget is defined in the `<Widget>` tag.  It is possible to define all of the page tags within the pageflow.xml, however this would lead to a large and difficult to read XML file.  Page reuse across different pageflows would not be possible.  To solve this problem, the `<Include>` tag allows for each page.xml file to be inserted.

The `<TransformationName>` tag specifies which transformation will be used when one page navigates to another page.  The types of transformation that exist are the following:

* PAGE_FLOW_UP
* PAGE_FLOW_DOWN
* PAGE_FLOW_RIGHT
* PAGE_FLOW_LEFT
* PAGE_FLOW_JUMP
* PAGE_SLIDE_UP
* PAGE_SLIDE_DOWN
* PAGE_SLIDE_RIGHT
* PAGE_SLIDE_LEFT
* PAGE_FADE_IN

The `<TransformationName>` tag can also be used on the Page widget.  The transformation on the Page Widget will override the transformation on the PageFlow widget.

In the above example we have a page1.xml and a page2.xml file.  The page1.xml contains a button, that when pressed will open page 2.

The page1.xml file example is shown:

```
<Widget>
    <Id>Page1</Id>
    <Class>Page</Class>
    <PreLoad>True</PreLoad>
    <X>0</X>
    <Y>0</Y>
    <W>100%</W>
    <H>100%</H>
    <Widgets>
        <Widget>
            <Class>BlueButton</Class>
            <Click>
                <Navigation>Page2</Navigation>
            </Click>
        </Widget>
    </Widgets>
</Widget>
```

The page1.xml uses the BlueButton that was defined in 1.5.6 Common.xml file section.

In the example above the <Id> tag has been set to Page1 the `<Class>` tag to Page and the position and size of the page has been set.
The BlueButton widget has been added to the page, with the click action.  This click action then navigates to Page2, when a user presses it.

Page2 will contain another BlueButton that closes the page, and returns the view to the previous page.  The page2.xml XML code is:

```
<Widget>
    <Id>Page2</Id>
    <Class>Page</Class>
    <PreLoad>True</PreLoad>
    <X>0</X>
    <Y>0</Y>
    <W>100%</W>
    <H>100%</H>
    <Widgets>
        <Widget>
            <Class>BlueButton</Class>
            <Click>
                <ClosePage>True</ClosePage>
            </Click>
        </Widget>
    </Widgets>
</Widget>
```

# Stages

There are number of stages that happen during a pages life.  A function can be defined for each stage within that cycle.  The function will be called when the page is at that stage.

The stages are:

Stage | Description
 --- | ---
Init | Function called when the widget is first created.  Signature: function(pageIn).
OpenPage | Function called just before a page is opened, not called on every redraw.  Signature: function(pageIn)
Redraw | Function called on each redraw of the widget.  Signature: function(pageIn)
AfterOpen | Function called after the page has been shown.  Signature: function(pageIn)
Close | Function called once just before the page is being closed:  Signature: function(pageIn)
AfterClose | Function called after page is fully closed:  Signature: function(pageIn)

An example page XML file is:
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget>
    <Id>MyPage</Id>
    <Class>StandardPage</Class>
    <PreLoad>True</PreLoad>
    <Widgets>
        ...
    </Widgets>
    <Style>
        <Colour>#00C8FA</Colour>
    </Style>
    <Stages>
        <Init>INIT_MY_PAGE</Init>
        <OpenPage>OPEN_MY_PAGE</OpenPage>
        <Redraw>REDRAW_MY_PAGE</Redraw>
        <AfterOpen>AFTER_OPEN_MY_PAGE</AfterOpen>
        <Close>CLOSE_MY_PAGE</Close>
        <AfterClose>AFTER_CLOSE_MY_PAGE</AfterClose>
    </Stages>
</Widget>
```

These stage functions will then be implemented in the JavaScript code as follows:
```
mm.App.addFunction("INIT_MY_PAGE", function(pageIn) {
    alert("On Init My Page");
});

mm.App.addFunction("OPEN_MY_PAGE", function(pageIn) {
    alert("On Open My Page");
});

mm.App.addFunction("REDRAW_MY_PAGE", function(pageIn) {
    alert("On Redraw My Page");
});

mm.App.addFunction("AFTER_OPEN_MY_PAGE", function(pageIn) {
    alert("On After Open My Page");
});

mm.App.addFunction("CLOSE_MY_PAGE", function(pageIn) {
    alert("On Close My Page");
});

mm.App.addFunction("AFTER_CLOSE_MY_PAGE", function(pageIn) {
    alert("On After Close My Page");
});
```

# JavaScript Functions

Sometimes it is necessary to manipulate the pages in JavaScript code.  A number of functions exist within Swanc that help with this.

The functions are the following:

Function | Example | Description
 --- | --- | ---
getPageInPageFlow(pageFlowIn, pageIdIn) | `var page = mm.Pages.getPageInPageFlow(pageFlow, "Page1");` | Returns a page that is stored in the page flow by its id.
openPageByPageId: function(pageFlowIn, pageIdIn) | `mm.Pages.openPageByPageId(pageFlow, "Page1");` | Opens a page that belong to the page flow by its page id.

# Swipe 

On a page it is possible to recognise when a user swipes a page.  It is possible to call an action when a user performs a swipe.  The different swipe actions that can be detected are:

* Swipe Left
* Swipe Right
* Swipe Down
* Swipe Up

An example of implementing a swipe action within the page XML is:

```
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget>
    <Id>MyPage</Id>
    <Class>StandardPage</Class>
    <PreLoad>True</PreLoad>
    <Widgets>
        ...
    </Widgets>
    <Style>
        <Colour>#00C8FA</Colour>
    </Style>
    <SwipeRight>
        <Navigation>Page1</Navigation>
    </SwipeRight>
    <SwipeLeft>
        <Navigation>Page2</Navigation>
    </SwipeLeft>
    <SwipeDown>
        <Action>SWIPE_DOWN_ACTION</Action>
    </SwipeDown>
    <SwipeUp>
        <ClosePage>True</ClosePage>
    </SwipeUp>
</Widget>
```

As is clearly shown a swipe can implement any of the following actions:

* Navigation : On a swipe this will navigate to the specified page.
* Action : On a swipe this will call a JavaScript function.  The function signature is `function(pageIn)`
* ClosePage : On a swipe this will close the current page.