# Pre-requisites

To develop with Swanc it is necessary to have some understanding of the following technologies:

* HTML5.  (Basic knowledge)
* JavaScript.
* XML

# Introduction

Swanc was developed by Marcus Mascord of CSC (mmascord@hotmail.com).  

Swanc is to be used with the HTML5 canvas tag.  Swanc is a HTML5 canvas framework and the main part of the framework is contained within a single JavaScript file called "mm.js".

The HTML5 canvas, is a rectangle canvas that is added to a HTML page.  The HTML5 canvas is primarily used for very graphical interactive applications such as games, graphs and animations etc.

The problem with the HTML5 canvas, is that the development time can be quite high. This is because it is just a blank canvas that the developer has to draw on.  This can lead to high development time.  

Using Swanc, the development time needed for the HTML5 canvas is greatly reduced.  

Swanc is designed for mobile devices with touch screens such as tablets and smart phones.  Swanc will work within standard desktop browser such as FireFox, Chrome and Safari.  As it is specifically designed for touch screens some of the interfaces may seem strange to a user with a mouse.

# Getting Started

To use Swanc, the HTML5 page such as index.html must contain the following skeleton as shown:

```
<!DOCTYPE html>    
<html>
    <head>  
    <link rel=StyleSheet type="text/css" href="css/mm.css" />
    <script type="text/javascript" src="jquery-1.8.2.min.js"></script>
    <script type="text/javascript" src="mm.js"></script>
    <script type="text/javascript" src="mm_ios.js"></script>
  </head>
  <body>
    <canvas id="canvasName" width="320px" height="480px"></canvas>	
    <div id="main"/>
    <div id="dpi"></div> 
  </body>
</html>
```

In the `<head>` tag it is necessary to include the “mm.css” stylesheet and “mm.js” and “mm_ios.js” script.  The “mm.js” script contains the bulk of the Swanc API.  The “mm_ios.js” is specific to the iOS operating system, please select the correct file as shown in the following table for the OS the development is for:

Operating System | JavaScript File
--- | --- 
iOS | mm_ios.js
Android | mm_android.js
Blackberry Playbook and BB10 | mm_blackberry.js
Firefox OS | mm_firefox.js
Windows Phone 8 | mm_wp8.js
Web Browser | mm_web_browser.js

The specific operating system JavaScript file is small, it is possible to recreate or reuse one for an operating system that has not been listed and that supports the HTML canvas tag. 

It is necessary to include jQuery version 1.8.2, this can be download from:
	
* www.jquery.com

The `<body>` tag must contain the HTML5 canvas as shown:

```
<canvas id="canvasName" width="320px" height="480px"></canvas>
```

Give the canvas tag an id, this can be anything you like and in this example it is “canvasName”.  You give the width and height of the canvas, again this can be size that you require.   Normally this is the size of the mobile device you are developing for.

Also a `<div>` tag is required as shown here with the id “main”, the id can be called anything you like; here it is “main”:

```
<div id="main"/>
```

This must be included because it is necessary for the Input widget, this will be explained later.

The `<div>` tag with the id equal to “dpi”, must be included.  The id must be “dpi”, this div is used by the Canvas Framework to calculate the size of the font on different devices.  This must be included as shown:

```
<div id="dpi"></div>
```

# Widgets

Swanc comes with a set of widgets.  A widget is a reusable piece of UI. 

There are two types of widgets a **normal widget** and a **container widget**.

A **container widget** is exactly the same as a **normal widget** the only difference is that it can contain other widgets within it.  In the documentation from now on when I refer to a widget, I may be referring to a **normal widget** or **container widget**. 

This version of Swanc contains the following widgets:

### Normal Widget:
* [Text](https://github.com/csc/Swanc/wiki/Text-Widget)
* [Input](https://github.com/csc/Swanc/wiki/Input-Widget)
* [Image](https://github.com/csc/Swanc/wiki/Image-Widget)
	
### Container Widgets:
* [Screen](https://github.com/csc/Swanc/wiki/Screen-Widget)
* [WidgetList](https://github.com/csc/Swanc/wiki/WidgetList-Widget)
* [Fragment](https://github.com/csc/Swanc/wiki/Fragment-Widget)
* [Circle](https://github.com/csc/Swanc/wiki/Circle-Widget)
* [Polygon](https://github.com/csc/Swanc/wiki/Polygon-Widget)
* [Animation](https://github.com/csc/Swanc/wiki/Animation-Widget)
* [Page](https://github.com/csc/Swanc/wiki/Page-Widget)
* [PageFlow](https://github.com/csc/Swanc/wiki/PageFlow-Widget)
 
## Screen Widget

The **Screen widget** needs specific explanation.  The HTML5 tag has been specified as:

```
<canvas id="canvasName" width="320px" height="480px"></canvas>
```	

The page will have a rectangular canvas with the width of 320, and the height of 480.  When initialising Swanc it is necessary to pass in the id of the canvas to be used, in this case “canvasName”.

Swanc will automatically create the **Screen widget** on initialisation.  This is the representation of the canvas, within Swanc.  

Every widget we add will be added to the Screen widget.  For that reason the **Screen widget** is a container widget because it contains other widgets.

The Screen widget can therefore be considered as the root widget to which all other widgets belong.  It has the exact same width and height that has been specified in the HTML5 canvas tag. 

# Widgets

Each widget has the **m** attribute, this can be considered “main widget” attributes.  As inheritance is not natural to JavaScript unlike Java, association has been used instead of inheritance. So instead of each component inheriting a class called Widget, each widget contains a link to the JavaScript “class” Widget.    

This link is held in the attribute **m**, so association is used instead of inheritance.
So to sum it up, each widget contains an association to the class *Widget* via the attribute called **m**.

The class **Widget** contains common attributes that are used in across all the widgets.  For example it contains the attributes **parent**, **l**, **x**, **y**, **w** and **h** among others.

# Parent Attribute

Each widget belongs to another widget except for the **Screen widget**, which is the **root widget**.

The attribute **parent** is an association to the **parent widget**.  So if we add a **List widget** to the canvas, its parent would be the **Screen widget**.  However if we add a **Fragment widget** to the **List widget** then its parent would be the **List widget**.  This is because the **List widget** is a container widget.

# Layer Attribute

The **l** attribute specifies which layer the widget is drawn on.  For example this is to handle the overlapping of different widgets.

The **l** attribute is a simple integer number, and it is possible to have as many layers as there are integer numbers.  This gives you more than enough layers for any application.  The higher the layer number, the higher the layer it is drawn in.   So a higher number layer is drawn on top of the lower layer number.

Note: A currently moving widget has the highest priority and is always drawn on top of all other layers.

So let us imagine that we want to draw three rectangles on top of each other, as shown.

![](https://github.com/csc/Swanc/raw/master/training/material/images/layers.png)

The pink rectangle was assigned the **l** = 1, the yellow **l** = 2 and the blue **l** = 3.  The higher layers are drawn on top of the lower layers.

It is not necessary to have incremental layers by one position, for example it may have been an advantage to set this as **l** 10, 20 and 30 instead of 1, 2 and 3.  This is an advantage because lets imagine later on you want to add a widget between the pink and the yellow rectangle.  Using the system 1, 2 and 3 you would have to change some layer numbers.

However in the system 10, 20 and 30, it is possible just to add the widget to a new layer 11 for example.  None of the other code will have to be modified. 

Also let us imagine we have used the system 1, 2 and 3, and we realise we need a widget under the layer 1.  This is easy; it is possible to use negative numbers, so for example we could add this widget to the layer -1.

This demonstrates how flexible the layer system is.

The layers work according to the parent widget.  For example if a Fragment widget contains a Button and Text widget, the layer of the Button and Text widget is relative to the Fragment widget and not the Screen widget. 

So let us imagine that we have 3 Fragment widgets with layers 1, 2 and 3.  Fragment 2 of layer 2 has the two widgets Button and Text.  If the Button has been set to layer 10 and the Text to layer 20 then the widgets will be drawn in this order:

* Draw fragment 1 which is layer 1.
* Draw fragment 2 which is layer 2.
    * Draw Button which is layer 10 with the parent fragment 2.
    * Draw Text which is layer 20 with the parent fragment 2.
* Draw box 3 which is layer 3.
	
As is clearly shown, the layers are relevant to the parent widget.  And the fragment 3 would be drawn above the Button and Text widget that belong to fragment 2.

**Note:** Many widgets can be added to the same layer.  However if they overlap there is no way to control how they overlap if they belong to the same layer.  So make sure these do not overlap otherwise undesirable affects could be introduced.

# X and Y Attributes

The **x** and **y** attributes specify the position of the widget, compared to its parent widget as specified in the parent attribute.  The **x** and **y** refer to the top left of the parent component as 0 and 0.  So **x** refers to the horizontal axis or going from left to right and **y** refers to the vertical axis or going from top to bottom as shown for the **Screen widget* of 1024 by 600.

![](https://github.com/csc/Swanc/raw/master/training/material/images/x_and_y.png)

When adding a widget to the Screen or composite widget it is possible to specify the **x** and **y** position in pixels or percentages.  Each widget has a specific add function that is used to create the widget.  As part of the add function we pass in the **x** and **y** position.  It is only possible to specify the percentage in the add function.  Once the widget has been created we can only change the **x** and **y** attribute by its pixel position.

Let us imagine in the add function we set that **x** = “10%” and **y** = “10%”.  This is relative to its parent.  In this example if this widget is added to the Screen component, then the x position is relative to the screen width 1024 pixels.  So in this example the “10%” will be converted to “10%” of 1024 which gives an **x** pixel position rounded to 102. Equally “10%” of the height of the screen is 60 as the screen height is 600.

This is relative to width and height of the parent widget.

On the add function it is possible to specify the **x** and **y** as pixels, this is done as so **x** = “50”, **y** = “100”.

The **x** and **y** attributes, once the widget has been added to the parent widget will be integer values.  The **x** and **y** position can be manipulated after this, but only by specifying the **x** and **y** pixel position as an integer value.

Some container widgets will ignore the **x** and **y** that has been specified to the widgets belonging to them when they were created.   

# Width and Height Attributes

The **w** and **h** attributes contain the width and the height of the widget.

Like the **x** and **y** attributes in the add function these can be specified as pixels or percentages.  The **w** and **h** attributes are calculated according to the **w** and **h** attributes of their parent.

However once the **w** and **h** attributes have been added they become integers that represent the pixel value.

So let us imagine for a screen with a width of 1024, if we set the width of the widget to “10%” this will be converted to the rounded value of 102 pixels.  Also if the height of the screen is 600 and the height attribute is set to “10%” then this will be converted to the rounded value of 60 pixels.

It is possible to set the height and width values in the add function of the widget in pixels as for example **h** = “10”, **w** = “10”.

# Alignment

Instead of using **x** and **y** attributes to position the widgets, it is possible to position the widgets using the align attributes.  The two align attributes are **alignHoz** and **alignVert**.
  
**AlignHoz**, aligns the widget horizontally within its parent it can take three values these are **LEFT**, **RIGHT** and **CENTER**.  The **LEFT** value will align the left edge of this widget to the left edge of its parent.  The **RIGHT** value will align the right edge of this widget to the right edge of its parent.  The **CENTER** value aligns the widget to the center of its parent.  The examples below show how a blue fragment is positioned within its parent, which is the black fragment:

### AlignHoz=LEFT

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_hoz_left.png)

### AlignHoz=CENTER

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_hoz_center.png)

### AlignHoz=RIGHT

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_hoz_right.png)

The blue fragment has been aligned to the very edge of the black fragment in the left and right example.  It may be necessary to align the blue fragment to the left or right but with some spacing.  This is possible with the **AlignSpacingHoz** attribute, this attribute is set with pixel value of the spacing.  Two examples are shown here:

### AlignHoz=LEFT, AlignSpacingHoz=20

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_hoz_left_20.png)

### AlignHoz=RIGHT, AlignSpacingHoz=20

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_hoz_right_20.png)

**AlignVert**, aligns the widget vertically within its parent it can take three values these are **TOP**, **BOTTOM** and **CENTER**.  The **TOP** value will align the top edge of this widget to the top edge of its parent.  The **BOTTOM** value will align the bottom edge of this widget to the bottom edge of its parent.  The **CENTER** value aligns the widget to the center of its parent.  The examples below show how a blue fragment is positioned within its parent, which is the black fragment:

### AlignVert=TOP

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_vert_top.png)

### AlignVert=BOTTOM

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_vert_bottom.png)

### AlignVert=CENTER

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_vert_center.png)

The blue fragment has been aligned to the very edge of the black fragment in the 
top and bottom example.  It may be necessary to align the blue fragment to the top or bottom but with some spacing.  This is possible with the **AlignSpacingVert** attribute, this attribute is set with pixel value of the spacing.  Two examples are shown here:

### AlignVert=TOP, AlignSpacingVert=10

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_vert_top_20.png)

### AlignVert=BOTTOM, AlignSpacingVert=10

![](https://github.com/csc/Swanc/raw/master/training/material/images/align_vert_bottom_20.png)

**Alignment Notes:**
* If the widget has been set with an **x** value and an **alignHoz** value, the **alignHoz** value will always override the **x** value.  The **x** value will be ignored.
* If the widget has been set with an **y** value and an **alignVert** value, the **alignVert** value will always override the **y** value.  The **y** value will be ignored.
* It is possible to mix **x** and **y** attributes with align attributes.  For example we could set x and **alignVert**, or we could set **y** and **alignHoz**.
* Some parent widgets will ignore the alignment values that have been set in the child widget.  Please see the detail for each parent widget.
* Alignment should be used where responsive design is required, it makes it easier to fit to different screen sizes.  Using fragments within fragments and alignments, the correct layout can be achieved across different devices.

# MVC – Layout Overview

It is possible to code all of the application using just JavaScript code with the Swanc API, however this is not recommended.  

Swanc allows for all UI widgets to be configured using XML.  This leads to good separation of the view from the controller code.  It is easy to change the appearance of the UI in XML without changing the underlying JavaScript code.

An example of this would be a button widget.  It is possible to define the colour, text, position and size of the button widget in XML.  The action when the user presses the button is a function within JavaScript code.   Therefore it is possible for the developer to change the colour, text, position and size of the button without changing the underlying code.

A Swanc application is build using a number of different XML files, including:

XML File | Description
--- | --- 	
common.xml | Contains information about common widgets that will be reused throughout the application.
pageflow.xml |	This indicates which pages are contained within this page flow.  More than one page flow can exist in this file.
page.xml | A page.xml file is necessary for each page within the application; it contains each widget within that page.  A different page file with a different name will be necessary for each page in the application.
messages.xml | This contains the text messages for the application so that it can easily be internationalized.  One of these files should be available for each language the application uses, for example English -> messages_en.xml and French -> messages_fr.xml.

# Common.xml (Overview)

The common.xml file contains information about common widgets that will be reused throughout the application.  

A good example might be a blue button.  To keep the look and feel of the application consistent from page to page, the blue button will be reused across different pages.  Instead of constantly redefining the blue button on each page where it will be used, it can simple be defined once in the common.xml file.

A common.xml file example defining the blue button is:

```
<?xml version="1.0" encoding="UTF-8"?>
<CommonWidgets>
    <WidgetSection>
        <Id>Main</Id> 
        <PreLoad>True</PreLoad> 
        <SectionWidgets>
            <Widget>
                <Id>BlueButton</Id>
                <Class>Fragment</Class>
                <X>10%</X>
                <AlignVert>TOP</AlignVert>
                <H>50</H>
                <W>80%</W>
                <L>1</L>
                <Style>
                    <Colour>#0066FF</Colour>
           	    </Style>
            </Widget>
        </SectionWidgets>
     </WidgetSection>
</CommonWidgets>
```

In the XML example above, we will ignore some of the tags that will be explained later in this documentation.  Take a look at the elements between the `<Widget>` and `</Widget>` tag, that defines the blue button.

The first tag that is important is the <Id> tag, this must be different for each widget defined within the common.xml file and it must be defined.  This is being set to “BlueButton” for this example, in fact what we are doing is defining a new class called “BlueButton” that will be used throughout our application.

The `<Class>` defines which class this widget belongs to, and in this example it is the “Fragment” class.  We could say “BlueButton” is a new class widget that inherits from the “Fragment” widget.

For this example the other tags are less important but they define the position, size and colour of the blue button.

The common.xml defines the attributes of this widget but it does not actually place it onto the screen within a page.  

In any of our page xml files, if we want to reuse this new widget “BlueButton” we simple need to add a reference to it in the page xml file, as:

```
<Widget>
                <Class>BlueButton</Class>
</Widget>
```

In this example, we only have to indicate what the class is for the widget.

The blue button will then be placed inside our page and shown to the user.  The position and size and colour of this button are defined in our common.xml file.  
It might be necessary to keep most of the characteristics of the blue button the same, but change its position just for this page.  This is possible, because any attribute can be overridden at page level.

For example to change its vertical alignment from top to bottom we can define our button as this in our page.xml file:

```
<Widget>
    <Class>BlueButton</Class>
    <AlignVert>BOTTOM</AlignVert>
</Widget>
```

The advantage of using the common.xml file and not defining the “BlueButton” widget separately in our page file is that:

* It cuts down on XML code, reuse.
* If we want to change an attribute, such as the colour of the blue button is that it will be changed across the whole application.

It is also possible to reuse the blue button in the JavaScript code.  To add the blue button to a page in JavaScript code, a code snippet is shown:

```
// Obtain the Widget Class “BlueButton”
var blueButtonClass = mm.App.getWidgetClass(“BlueButton”);
// Instantiate a new “BlueButton” instance
var newBlueButton = mm.App.addWidgetX(null, blueButtonClass);
// Add the new blue button to the page
mm.App.add(page, newBlueButton);
```

As a rule of thumb, the UI elements should be defined in the XML files and as the examples here show it is easier.  However there may be times when it is necessary to use JavaScript code in which case it is possible.

In the blue button example we just created one simple widget within the common.xml file.  It is also possible to create very complex widgets within the common.xml that contain widgets within widgets.  An example of this is that our application might require a header that will be reused across all the pages.  This header contains a back button and header text.  

In this example we can create our new “Header” class widget, this widget will be of the class Fragment.  Within this widget class we can define a back button as an image widget and a text widget, these will be placed inside the <Widgets> tag so they will be child widgets of our “Header”.  

Ignoring the standard tags within the common.xml file, our header can be defined as:

```  
<Widget>
    <Id>Header</Id>
    <Class>Fragment</Class>
    <X>0</X>
    <AlignVert>TOP</AlignVert>
    <H>50</H>
    <W>100%</W>
    <L>1</L>
    <Style>
        <Colour>#FFFFFF</Colour>
    </Style>
    <Widgets>
        <Widget>
	    <Id>BackButton</Id>
	    <Class>Image</Class>
	    <H>32</H>
            <W>32</W>
	    <L>1</L>
	    <AlignHoz>LEFT</AlignHoz>
	    <AlignVert>CENTER</AlignVert>
            <Src>images/back_button_img.png</Src>
	    <Click>
	        <ClosePage>True</ClosePage>
	    </Click>
        </Widget>
	<Widget>
	     <Id>HeaderText</Id>
             <Class>Text</Class>
             <AlignHoz>CENTER</AlignHoz>
	     <AlignVert>CENTER</AlignVert>
	     <Style>
	         <Colour>#000000</Colour>
	     </Style>
	     <Font>Arial</Font>
	     <FontSize>18</FontSize>
	     <Text>Header</Text>
        </Widget>
    </Widgets>
</Widget>
```

From this example a new widget class has been created which is called “Header”, inside the “Header” we have a back button called “BackButton” that when pressed will return the user to the previous page.  The “Header” contains header text called “HeaderText”, that will contain the name of the page.  I will not go into detail here about each tag, however if you are interested please check out the details for the “Fragment”, “Image” and “Text” widgets.

It is now possible to use this new widget class “Header” within our page xml file.  In this page.xml file it is necessary to set the text value of the “HeaderText” to the name of the page, this will change for each page.  This example shows how that is possible, this page will have the header “Start Page”.

```
<Widget>
    <Class>Header</Class>
    <Widgets>
        <Widget>
            <Id>HeaderText</Id>
	    <Text>Start Page</Text>
        </Widget>
    </Widgets>
</Widget>
```

We want to override the “text” attribute of the “HeaderText” widget, however we do not want to create a new widget within the “Header” widget.  To override the “HeaderText” we do not specify the “Class” as “HeaderText”, we must specify the “Id” so that the canvas framework knows we are referring to this widget.
For example for another page, let us call it “Contact Page” it may be necessary to add another widget to the header.  This widget is an information button, which the user presses to get information.  The header widget with this new information button can be added to the page as:

```
<Widget>
    <Class>Header</Class>
    <Widgets>
        <Widget>
	    <Id>HeaderText</Id>
	    <Text>Contact Page</Text>
        </Widget>
        <Widget>
	    <Class>Image</Class>
	    <H>32</H>
            <W>32</W>
	    <L>1</L>
	    <AlignHoz>Right</AlignHoz>
	    <AlignVert>CENTER</AlignVert>
            <Src>images/info_button_img.png</Src>
	    <Click>
	         <Navigation>InfoPage</Navigation>
	    </Click>
	</Widget>
    </Widgets>
</Widget>
```

As is shown in this example, we have used the id for “HeaderText” so we are referring to the one that has already been defined in the “Header” widget in the common.xml.  We are overriding it and setting its text to “Contact Page”.  The logic works like this:

* If the id specified can be found above in the same parent that is specified in the common.xml file than it is overridden.
* If the id specified could not be found above in the same parent or if an id has not been set a new widget is created and added to its parent widget.
	
The widget that has been added is the new information button that is of the class “Image”.

# Page and PageFlow (Overview)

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

The `<TransformationName>` tag specifies which transformation will be used when one page navigates to another page.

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

For a more in depth look into the [PageFlow](https://github.com/csc/Swanc/wiki/PageFlow-Widget) and [Page](https://github.com/csc/Swanc/wiki/Page-Widget) click HERE.

# Swanc Modules

Swanc API is contained within the mm.js file.  This file uses the JavaScript Module Pattern.  The Swanc API is split up into a number of modules to organize the code.  These modules are:


Module | Description
 --- | ---
App | This is an important module in that it handles, what may be called as Controller events such as starting the Swanc.  It can be considered a Façade to the Swanc API as this is the module that will be used to access many of the Swanc functions from your application JavaScript code. 
FW | This module contains all the main functions for the Swanc framework.  This can be considered the workhorse of Swanc.  It may be necessary on occasions to use the functions within it from your application, but these will be rare.  This therefore is for internal use only.
MovingTargets |	This module contains the functions that are necessary for drag and drop functionalities.  This is for internal use and will only on rare occasions need to be used from your application.
Container | These functions are used to handle container widgets.  This is for internal use and will only on rare occasions need to be used from your application.
Widgets	| Provides generic functions that are used by all widgets.  This is for internal use and will only on rare occasions need to be used from your application.
Texts |	Provides functionalities for the Text widget, including the add functions.  The add functions can be used by your application to add Text widgets using JavaScript.  The other functions are mainly for internal use only.  
Inputs | Provides functionalities for the Input widget, including the add functions.  The add functions can by used by your application to add Input widgets using JavaScript.  The other functions are mainly for internal use only.  
Animations | Provides functionalities for the Animation widget, including the add functions.  The add functions can by used by your application to add Animation widgets using JavaScript.  The other functions are mainly for internal use only.  
Fragments | Provides functionalities for the Fragment widget, including the add functions.  The add functions can by used by your application to add Fragment widgets using JavaScript.  The other functions are mainly for internal use only.  .
Circles	| Provides functionalities for the Circle widget, including the add functions.  The add functions can by used by your application to add Circle widgets using JavaScript.  The other functions are mainly for internal use only.  
Polygons | Provides functionalities for the Polygon widget, including the add functions.  The add functions can by used by your application to add Polygon widgets using JavaScript.  The other functions are mainly for internal use only.  
Lists | Provides functionalities for the WidgetList widget, including the add functions.  The add functions can by used by your application to add WidgetList widgets using JavaScript.  The other functions are mainly for internal use only.  
Images | Provides functionalities for the Image widget, including the add functions.  The add functions can by used by your application to add Image widgets using JavaScript.  The other functions are mainly for internal use only.  
Shapes | Provides functionalities for shapes including circles, rectangle and polygons etc.  This is for internal use only.
Pages | Provides functionalities for the Page and PageFlow widget, including the add functions.  The add functions can by used by your application to add Page and PageFlow widgets using JavaScript.  The other functions are mainly for internal use only.  
PageFlowJump | Handles page jump transitions.  This is for internal use only.
PageFlowDown | Handles page flow down transitions.  This is for internal use only.
PageFlowLeft | Handles page flow left transitions.  This is for internal use only.
PageFlowRight | Handles page flow right transitions.  This is for internal use only.
PageFlowUp | Handles page flow up transitions.  This is for internal use only.
PageSlideUp | Handles page slide up transitions.  This is for internal use only.
PageSlideDown | Handles page slide down transitions.  This is for internal use only.
PageSlideLeft | Handles page slide left transitions.   This is for internal use only.
PageSlideRight | Handles page slide right transitions.  This is for internal use only.
PageFadeIn | Handles page fade in/out transitions.  This is for internal use only.
XML | This has the functionalities for reading all the XML configuration files.  This is for internal use only.

# How to add Widget

When a Swanc application is initialized it will always have the Screen widget as the root widget.  In an application that is only one screen then widgets can be added directly to the Screen widget.  A more common application has a number of pages.  In a multi-page application it is normal to use page flows and the Page widget.  The widgets will be added to the page widget.

There a number of different ways a widget can be added.  These include using XML configuration or using JavaScript code.  The different ways described here will be:

* Add a widget to the page in XML
* Add a widget to the page in XML reusing the widget defined in the common XML file.
* Add a widget to the page using JavaScript.
* Add a widget to the page using JavaScript reusing the widget defined in the common XML file.

An example will be given using the Text widget, with the classic “Hello World!” text.

### Add a widget to a page in XML

To add a Text widget with the text “Hello World!” it is just necessary to add the widget to the page.xml file as shown.  The text will be shown on the screen.

MainPage.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget> 
    <Id>MainPage</Id>
    <Class>Page</Class>
    <Widgets>
        <Widget> 		
            <Class>Text</Class>  
            <L>1</L>
            <AlignHoz>CENTER</AlignHoz>
            <AlignVert>CENTER</AlignVert>
            <Text>Hello World!</Text>
            <Style>
                 <Colour>#000000</Colour>  
            </Style>
            <Font>Arial</Font>
        </Widget>
    </Widgets>
</Widget>
```
### Add a widget to the page in XML reusing the widget defined in the common XML file.

In the common.xml define the text widget “Hello World!” as in the previous example however it must be given an ID value as shown:

Common.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<CommonWidgets>
    <WidgetSection>
        <Id>Main</Id>  
        <PreLoad>True</PreLoad>         
 	<SectionWidgets>
            <Widget>
                <Id>HelloWorldText</Id>
                <Class>Text</Class>  
                <L>1</L>
                <Style>
                    <Colour>#000000</Colour>  
                </Style>
                <Font>Arial</Font>
                <FontSize>14</FontSize>
                <AlignHoz>CENTER</AlignHoz>
                <AlignVert>CENTER</AlignVert>
                <Text>Hello World!</Text>
            </Widget>
        </SectionWidgets>
    </WidgetSection>
</CommonWidgets>
```

MainPage.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget> 
    <Id>MainPage</Id>
    <Class>Page</Class>
    <Widgets>
        <Widget>
            <Class>HelloWorldText</Class>
       	</Widget>
    </Widgets>
</Widget>
```

The text widget has been defined in the common.xml file.  The widget has been placed on to the MainPage.xml file using the “Class” attribute.  The “Class” attribute value is set to "HelloWorldText" this refers to the "Id" attribute that was specified in the common.xml file.  In this example the "HelloWorldText" as defined in the common.xml file, can be reused across any part of the application.

The widget in the MainPage.xml inherits the properties of the class "HelloWorldText" defined in the common.xml file.  It is possible to override any of those properties.  For example the "FontSize" is set to "14", this can be changed to "20" in the MainPage.xml as shown:

MainPage.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget> 
    <Id>MainPage</Id>
    <Class>Page</Class>
    <Widgets>
        <Widget>
            <Class>HelloWorldText</Class>
            <FontSize>20</FontSize>
       	</Widget>
    </Widgets>
</Widget>
```




### Add a widget to the page using JavaScript.

Pages have a number of stages and functions for each of those stages can be defined in JavaScript code.  To add the hello world text to the page using JavaScript, a good example would be to do it in the page initialisation.  The function that is called when the page is initialised can be set within the MainPage.xml file as shown:

MainPage.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget> <!-- AT THIS LEVEL MUST BE WIDGET -->
    <Id>MainPage</Id>
    <Class>Page</Class>
    <Widgets>
    </Widgets>
    <Stages>
        <Init>INIT_PAGE</Init>
    </Stages>
</Widget>
```

Within the JavaScript file, in this example it will be called mainpage.js it is necessary to add the function "INIT_PAGE" that has been specified in the MainPage.xml file above.  This function will be called when the page is first initialised.  Within this function it is then possible to add a Text widget in code as shown:

```
// ADD INIT PAGE FUNCTION
mm.App.addFunction("INIT_PAGE", function(pageIn) {
                        
    // CREATE THE STYLE FOR THE TEXT WIDGET
    var style = new mm.WidgetStyle();
    style.colour = "#000000";
                        	
    // CREATE THE TEXT WIDGET WITH THE TEXT "Hello World!";
    var textWidget = mm.Texts.add("helloWorldText", null, "20", "20", 10, "Hello World!", style, "Arial", 14);
                        		
    // ADD THE TEXT WIDGET TO THE PAGE
    mm.App.add(pageIn, textWidget); 
});
```

The code is quite self explanatory, more information on each widget and the attributes that it contains will be detailed later in this document.


### Add a widget to the page using JavaScript reusing the widget defined in the common XML file.

In this example the "HelloWorldText" widget will be reused within JavaScript to create the text widget.  It is necessary to have the common.xml file as in the previous examples as shown:

Common.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<CommonWidgets>
    <WidgetSection>
        <Id>Main</Id>  
        <PreLoad>True</PreLoad>         
 	<SectionWidgets>
            <Widget>
                <Id>HelloWorldText</Id>
                <Class>Text</Class>  
                <L>1</L>
                <Style>
                    <Colour>#000000</Colour>  
                </Style>
                <Font>Arial</Font>
                <FontSize>14</FontSize>
                <AlignHoz>CENTER</AlignHoz>
                <AlignVert>CENTER</AlignVert>
                <Text>Hello World!</Text>
            </Widget>
        </SectionWidgets>
    </WidgetSection>
</CommonWidgets>
```

The MainPage.xml will contain the "INIT_PAGE" function as its initialisation code as in the previous example.  This will call the "INIT_PAGE" function within the JavaScript file mainpage.js as shown:

MainPage.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<Widget> <!-- AT THIS LEVEL MUST BE WIDGET -->
    <Id>MainPage</Id>
    <Class>Page</Class>
    <Widgets>
    </Widgets>
    <Stages>
        <Init>INIT_PAGE</Init>
    </Stages>
</Widget>
```

The function will obtain the widget class from the common.xml file using the following line of code:
```
var widgetClass = mm.App.getWidgetClass("HelloWorldText");
```
This widgetClass can then be used to instantiate a new text widget using this line of code:
```
var textWidget = mm.App.addWidgetX("helloWorldText", widgetClass);
```

The widget is then added to the page as in the previous example.  The full code for this JavaScript function is:

```
// ADD INIT PAGE FUNCTION
mm.App.addFunction("INIT_PAGE", function(pageIn) {
                        
    // GET THE WIDGET CLASS
    var widgetClass = mm.App.getWidgetClass("HelloWorldText");
                        		
    // CONVERT THE WIDGET CLASS INTO TEXT WIDGET
    var textWidget = mm.App.addWidgetX("helloWorldText", widgetClass);
                        		
    // ADD THE TEXT WIDGET TO THE PAGE
    mm.App.add(pageIn, textWidget); 
}); 
```

The same lines of code can be used to add any type of widget.

# App Module

This is an important module in that it handles, what may be called Controller events such as starting Swanc. It can be considered a Façade to the Swanc API as this is the module that will be used to access many of the Swanc functions from your application JavaScript code.

The list of functions are described here:

### mm.App.initCanvas(canvasNameIn)

This function initialises the canvas when no XML files are used.  The "canvasNameIn" is the id of the canvas that is specified on the html page.  An example id is "canvasSwanc" defined on the HTML page as:
```
<canvas id='canvasSwanc' width='320px' height='480px'></canvas>
```
The calling of this JavaScript code in this example is:
```
mm.App.initCanvas('canvasSwanc');

// ONCE THE CANVAS HAS BEEN INITIALISED IT CAN BE STARTED
mm.App.start();
```
This function does not perform any scaling of the canvas.
 
### mm.App.initCanvasXML(canvasNameIn, commonFileIn, pageFlowFileIn, callback)

This function initialises the canvas with the common.xml and pageflow.xml files.

Input:
    canvasNameIn: is the name of the HTML5 Canvas tag id as specified in the body of HTML page.  (index.html).
    commonFileIn: this is the path + filename of the common.xml file.
    pageFlowFileIn: this is the path + filename of the pageflow.xml file.
Output:
    callback: This is a function that is called once the Canvas API has been initialised.  

A calling example of this JavaScript code is:
```
mm.App.initCanvasXML("canvasSwanc", "config/app/common.xml", "config/app/pageflow.xml", function() {
    // ONCE THE CANVAS HAS BEEN INITIALISED IT CAN BE STARTED
    mm.App.start();
});
```

This function does not perform any scaling of the canvas.

### mm.App.initCanvasScale(canvasNameIn, originalWidthIn, originalHeightIn) 

This function initialises the canvas when no XML files are used.  The "canvasNameIn" is the id of the canvas that is specified on the html page.  

This function will scale the application to the size of the canvas tag.  As an example let us imagine an iPhone application was developed using Swanc.  The iPhone 4 has a pixel size of 320px x 480px.  The widgets were arranged according to the iPhone 4 screen size.  Now we want to use the same code on an Android device with a screen size of 720px x 1280px.  So that we do not rewrite the application it is possible to resize the application automatically by initialising it using this function.  The screen automatically scales to the Android device.  For this to work it is necessary to pass in the original height and width the application was developed for.  An example is:

HTML Page:
```
<canvas id='canvasSwanc' width='720px' height='1280px'></canvas>
```
The calling of this JavaScript code in this example is:
```
mm.App.initCanvasScale('canvasSwanc', 320, 480);

// ONCE THE CANVAS HAS BEEN INITIALISED IT CAN BE STARTED
mm.App.start();
```

### mm.App.initCanvasXMLScale(canvasNameIn, commonFileIn, pageFlowFileIn, originalWidthIn, originalHeightIn, callback)

This function initialises the canvas with the common.xml and pageflow.xml files.

Input

	canvasNameIn: Is the name of the HTML5 Canvas tag id as specified in the body of HTML page.  (index.html).

	commonFileIn: This is the path + filename of the common.xml file.

	pageFlowFileIn: This is the path + filename of the pageflow.xml file.

	originalWidthIn: The width in pixels the application was originally developed for.

	originalHeightIn: The height in pixels the application was originally developed for.

Output

	callback: This is a function that is called once the Canvas API has been initialised.

This function will scale the application to the size of the canvas tag.  As an example let us imagine an iPhone application was developed using Swanc.  The iPhone 4 has a pixel size of 320px x 480px.  The widgets were arranged according to the iPhone 4 screen size.  Now we want to use the same code on an Android device with a screen size of 720px x 1280px.  So that we do not rewrite the application it is possible to resize the application automatically by initialising it using this function.  The screen automatically scales to the Android device.  An example is:

HTML Page:
```
<canvas id='canvasSwanc' width='720px' height='1280px'></canvas>
```
A calling example of this JavaScript code is:
```
mm.App.initCanvasXMLScale("canvasSwanc", "config/app/common.xml", "config/app/pageflow.xml", 320, 480, function() {
    // ONCE THE CANVAS HAS BEEN INITIALISED IT CAN BE STARTED
    mm.App.start();
});
```

### mm.App.start()

This function starts the framework, and should be called after one of the initialise functions has been completed.  An example in JavaScript code is:
```
mm.App.initCanvasXML("canvasSwanc", "config/app/common.xml", "config/app/pageflow.xml", function() {
    // ONCE THE CANVAS HAS BEEN INITIALISED IT CAN BE STARTED
    mm.App.start();
});
```

### mm.App.initMessages: function(xmlNameIn, messageSection, callback)

If the app uses different languages, it is a good idea to put them in the messages.xml file.
A message.xml file, will be different for each language the application supports. i.e English = messages_en.xml, French = messages_fr.xml.
You should place logic in your JavaScript code to select the correct language based on the user's preference.
                
The initMessages function, loads this file into memory.  This should be called before calling any of the initCanvas methods.
                
Input

    xmlNameIn: path + filename of the messages.xml file.

    messageSection: The message section to be loaded, this is set in the tag <Id> in the tag <MessageSection>

Output

    callback: Called once the messages.xml file has been loaded.

An example of the messages.xml file is:
```
<?xml version="1.0" encoding="UTF-8"?>
<Message>
    <MessageSection>
        <Id>Main</Id>
        <Messages>
            <M id="MSG_HELLO_WORLD">Hello World!</M>
        </Messages>
    </MessageSection>
</Message>
```
An example of calling this function in JavaScript code is:
```
mm.App.initMessages("config/messages/messages_en.xml", "Main", function() {

	mm.App.initCanvasXML("canvasSwanc", "config/app/common.xml", "config/app/pageflow.xml", function() {

		// START THE APP
		mm.App.start();
		
	});

});
```

### mm.App.getCanvas()

This returns the actual HTML5 canvas.  The JavaScript code example of calling this function is:
```
var htmlCanvas = mm.App.getCanvas();
```

### mm.App.getScreen()

This returns the [Screen widget](https://github.com/csc/Swanc/wiki/Screen-Widget) for this application.  The JavaScript code example of calling this function is:
```
var screen = mm.App.getScreen();

// HEIGHT OF THE SCREEN
var height = screen.m.h;
```

### mm.App.addFunction(nameIn, functionIn)

Use this to add an external function.  This function can then be used by the XML files.  The name must be unique each time.
                
Input

    nameIn: Name of the function i.e "myFunction".
    functionIn: The actual function i.e myFunction() { .... }

The JavaScript code example of calling this function is:
```
// ADD PRESS ME BUTTON ACTION
mm.App.addFunction("PRESS_ME_BUTTON_ACTION", function(buttonIn, xIn, yIn) {
	// SIMPLE HELLO WORLD ALERT
	alert(mm.App.getMessage("MSG_HELLO_WORLD"));
});
```

### mm.App.getFunction(functionWidgetIn)

Returns the actual function, that was added in the method mm.App.addFunction.
                    
Input

    functionWidgetIn:  WidgetFunction or String.  This must have either the name or executable set.

Output
    Function

The JavaScript code example of calling this function is:
```
var function = mm.App.getFunction("PRESS_ME_BUTTON_ACTION");
```

### mm.App.setDeviceType(deviceTypeIn)

This sets the device type.  The device types currently are an Enum of the following:
```
mm.DEVICE_WP8    // Microsoft Windows Phone 8.
mm.DEVICE_FIREFOX // Firefox phone.
mm.DEVICE_ANDROID // Google Android Phones.
mm.DEVICE_BLACKBERRY  // Blackberry BB10 OS or PlayBook OS.
mm.DEVICE_OTHER    // Any other OS, normally a browser.
mm.DEVICE_IOS  // Apple iOS including iPhone and iPad.
```
An example of setting the device to IOS is:
```
mm.App.setDeviceType(mm.DEVICE_IOS);
```

### mm.App.getDeviceType()

This returns the device type.  The device type values are:
```
mm.DEVICE_WP8    // Microsoft Windows Phone 8.
mm.DEVICE_FIREFOX // Firefox phone.
mm.DEVICE_ANDROID // Google Android Phones.
mm.DEVICE_BLACKBERRY  // Blackberry BB10 OS or PlayBook OS.
mm.DEVICE_OTHER    // Any other OS, normally a browser.
mm.DEVICE_IOS  // Apple iOS including iPhone and iPad.
```
An example of checking the device is:
```
switch (mm.App.getDeviceType()) {
    case mm.DEVICE_WP8:
        alert("Windows Phone 8");
        break;
    case mm.DEVICE_FIREFOX:
        alert("Firefox Phone");
        break;
    case mm.DEVICE_ANDROID:
        alert("Android");
        break;
    case mm.DEVICE_BLACKBERRY:
        alert("BlackBerry");
        break;
    case mm.DEVICE_OTHER:
        alert("Other");
        break;
    case mm.IOS:
        alert("Apple IOS");
        break;
}
```

### mm.App.getWidgetClass(idIn)

Returns the WidgetClass that is configured in the commons.xml file.

An example widget defined in the common.xml file is:
```
<Widget>
	<Id>SwancPage</Id>
	<Class>Page</Class>
	<X>0</X>
	<Y>0</Y>
	<H>100%</H>
	<W>100%</W>
	<Style>
		<Colour>#FFFFFF</Colour>  
	</Style>
</Widget>
```

To get the "SwancPage" WidgetClass in JavaScript code use:
```
var swancPageWidgetClass = mm.App.getWidgetClass('SwancPage');
```

### mm.App.addWidgetX(idIn, widgetClassIn)

This converts a WidgetClass into an actual widget instance.  A WidgetClass is stored in the common.xml file or pages files.
                
For a JavaScript developer it is only possible to get a WidgetClass that is stored in the common.xml file.
To get the WidgetClass from the common.xml file use this code:
```               
mm.App.getWidgetClass
```
               
This class actually creates the actual widget instance.  The WidgetClass could contain a big structure, for example a Fragment with many child widgets.  The whole structure will be instanciated.
                
Input
```
idIn: String: This will be the id for this new instance, as stored in widget.m.id.  If this is null, the id will be generated.
widgetClassIn: WidgetClass: This is the actual widget class to be converted.
```
Output
```
    The new widget instance.
```                
An example of using this in conjunction with getWidgetClass.
common.xml:
An example widget defined in the common.xml file is:
```
<Widget>
	<Id>SwancPage</Id>
	<Class>Page</Class>
	<X>0</X>
	<Y>0</Y>
	<H>100%</H>
	<W>100%</W>
	<Style>
		<Colour>#FFFFFF</Colour>  
	</Style>
</Widget>
```
JavaScript code:
```
var swancPageWidgetClass = mm.App.getWidgetClass('SwancPage');
var swancPage = mm.App.addWidgetX("mySwancPage", swancPageWidgetClass);
```

### mm.App.add(containerWidget, widget) or mm.App.add(widget)

This function can be used to either add a widget to the screen, or add a widget to a container widget.
                
To add a widget to the screen widget use as:
```                
mm.App.add(widget);
```                
To add a widget to a container widget use:
```                
mm.App.add(containerWidget, widget);
```

### mm.App.repaint()

This function forces a repaint of the whole screen.
                
This should not need to be called very often, for example on an action etc this is called automatically.
Should only be used for very specific cases.

An example in JavaScript code is:
```
mm.App.repaint();
```

### mm.App.repaintWidget(widgetIn)

This function forces a repaint of a specific widget not the whole screen.  To repaint the whole screen use:
```
mm.App.repaint()
```             
This should be used with caution, as it may sometimes give undesirable results.
                
This should not need to be called very often, for example on an action etc a repaint is called automatically.
Should only be used for very specific cases.

An example in JavaScript is:
```
mm.App.repaintWidget(myWidget);
```

### mm.App.deleteWidgetFromParent(widgetIn)

This function deletes a widget from it is parent widget.  If no parent exists, then this does nothing.
This does not actually remove the widget from memory, it just disconnects it from its parent.

An example in JavaScript is:
```
mm.App.deleteWidgetFromParent(myWidget);
```

### mm.App.deleteAllChildWidgets(containerIn)

This function deletes all the child widgets from the container widget.  It does not actually remove the child
widgets from memory, it just disconnects them from the parent widget.

An example in JavaScript is:
```
mm.App.deleteAllChildWidgets(myFragment);
```

### mm.App.getWidget(containerIn, idIn)

This function returns a widget within its container widget by the id of the widget as in widget.m.id.

An example in JavaScript is:
```
var myWidget = mm.App.getWidget(myFragment, "MyWidget");
```

### mm.App.getMessage(idIn)

Text messages are stored in the messages.xml file.  This gets the text from the name of the message.  Each message is stored in the tag <M>, the id attribute in this tag refers to the message name.  The <M> tag value is the actual text to be displayed to the user.

An example of the messages.xml file is:
```
<?xml version="1.0" encoding="UTF-8"?>
<Message>
    <MessageSection>
        <Id>Main</Id>
        <Messages>
            <M id="MSG_HELLO_WORLD">Hello World!</M>
        </Messages>
    </MessageSection>
</Message>
```
To get the Hello World message in JavaScript use:
```
var messageText = mm.App.getMessage("MSG_HELLO_WORLD");
alert(messageText);
```

### mm.App.getPageForWidget(widgetIn)

This function returns the page widget, that this widget belongs to.  If this widget is not on a page, null is returned.

A JavaScript example is:
```
var page = mm.App.getPageForWidget(myWidget);
```

### mm.App.getPageFlowForWidget(widgetIn)

This function returns the pageflow widget, that this widget belongs to.

A JavaScript example is:
```
var pageFlow = mm.App.getPageFlowForWidget(myWidget);
```



### THIS DOCUMENT IS NOT FINISHED AND IS BEING UPDATED