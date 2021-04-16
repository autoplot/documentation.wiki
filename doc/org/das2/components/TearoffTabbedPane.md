# org.das2.components.TearoffTabbedPaneLike the Swing TabbedPane, but this allows the tabs to be 
 removed to other windows or other TearoffTabbedPanes.
TearoffTabbedPane( )
create a new TearoffTabbedPane

***
<a name="addTab"></a>
# addTab
addTab( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a> icon, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
title - a String
<br>icon - a Icon
<br>component - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addTab&unscoped_q=addTab">[search for examples]</a>

addTab( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
addTab( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a> icon, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> component, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tip ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="dock"></a>
# dock
dock( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

return the component into this TearoffTabbedPane.

### Parameters:
c - the component.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=dock&unscoped_q=dock">[search for examples]</a>

***
<a name="getFrameComponentListener"></a>
# getFrameComponentListener
getFrameComponentListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> panel1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> frame1, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> panel2, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> frame2, Object direction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ComponentListener.html">java.awt.event.ComponentListener</a>

get the listener that will keep the two JFrames close together

### Parameters:
panel1 - component within the master frame.
<br>frame1 - master frame that controls.
<br>panel2 - component within the compliant frame
<br>frame2 - compliant frame that follows.
<br>direction - the direction, which is STICK_RIGHT (private) or null

### Returns:
a listener

<a href="https://github.com/autoplot/dev/search?q=getFrameComponentListener&unscoped_q=getFrameComponentListener">[search for examples]</a>

***
<a name="getTabByTitle"></a>
# getTabByTitle
getTabByTitle( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a>

return the tab contents, the first tab with this name.

### Parameters:
title - a String

### Returns:
the component in this tab.

<a href="https://github.com/autoplot/dev/search?q=getTabByTitle&unscoped_q=getTabByTitle">[search for examples]</a>

***
<a name="hideMouseAdapter"></a>
# hideMouseAdapter
hideMouseAdapter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

I needed a way to hide the mouseAdapter, since we can't do this automatically.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=hideMouseAdapter&unscoped_q=hideMouseAdapter">[search for examples]</a>

***
<a name="insertTab"></a>
# insertTab
insertTab( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a> icon, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> component, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> tip, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
title - a String
<br>icon - a Icon
<br>component - a Component
<br>tip - a String
<br>index - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=insertTab&unscoped_q=insertTab">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="peek"></a>
# peek
peek(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

show all the tabs descriptions

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=peek&unscoped_q=peek">[search for examples]</a>

***
<a name="remove"></a>
# remove
remove( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
c - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=remove&unscoped_q=remove">[search for examples]</a>

***
<a name="removeTabAt"></a>
# removeTabAt
removeTabAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
index - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeTabAt&unscoped_q=removeTabAt">[search for examples]</a>

***
<a name="setSelectedIndex"></a>
# setSelectedIndex
setSelectedIndex( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
index - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSelectedIndex&unscoped_q=setSelectedIndex">[search for examples]</a>

***
<a name="setSelectedTab"></a>
# setSelectedTab
setSelectedTab( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this will set the selected tab, or raise the babysitter

### Parameters:
title - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSelectedTab&unscoped_q=setSelectedTab">[search for examples]</a>

***
<a name="slideRight"></a>
# slideRight
slideRight( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> tabIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

instead of undocking, "slide" the component into a second JFrame that follows the first.
 This may create the JFrame that accepts tabs.

### Parameters:
tabIndex - the tab to slide (0 is the left or first tab)

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=slideRight&unscoped_q=slideRight">[search for examples]</a>

***
<a name="tearOff"></a>
# tearOff
tearOff( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> tabIndex, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Container.html">java.awt.Container</a> newContainer ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
tabIndex - a int
<br>newContainer - a Container

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=tearOff&unscoped_q=tearOff">[search for examples]</a>

