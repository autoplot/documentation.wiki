# org.autoplot.help.AutoplotHelpSystemEncapsulates JavaHelp functionality for convenient access by components.
***
<a name="displayDefaultHelp"></a>
# displayDefaultHelp
displayDefaultHelp(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Display the help window with default page displayed

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=displayDefaultHelp&unscoped_q=displayDefaultHelp">[search for examples]</a>

***
<a name="displayHelpFromEvent"></a>
# displayHelpFromEvent
displayHelpFromEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a ActionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=displayHelpFromEvent&unscoped_q=displayHelpFromEvent">[search for examples]</a>

displayHelpFromEvent( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e, Object focus ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getHelpSystem"></a>
# getHelpSystem
getHelpSystem(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/help/AutoplotHelpSystem.html">org.autoplot.help.AutoplotHelpSystem</a>

Returns a reference to the help system, or <code>null</code> if it hasn't been
 initialized.

### Returns:
the single instance

<a href="https://github.com/autoplot/dev/search?q=getHelpSystem&unscoped_q=getHelpSystem">[search for examples]</a>

***
<a name="initialize"></a>
# initialize
initialize( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> uiBase ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
uiBase - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=initialize&unscoped_q=initialize">[search for examples]</a>

***
<a name="registerHelpID"></a>
# registerHelpID
registerHelpID( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> helpID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Components can call this method to register a help ID string.  The JavaHelp
 system will use this ID string as a hash key to find the correct HTML file
 to display for context-sensitive help.

 TitledBorder panels and children that are TitledBorders will have their
 title behave like a link into the documentation.

### Parameters:
c - a Component
<br>helpID - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=registerHelpID&unscoped_q=registerHelpID">[search for examples]</a>

***
<a name="unregisterHelpID"></a>
# unregisterHelpID
unregisterHelpID( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> helpID ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove the component.

### Parameters:
c - a Component
<br>helpID - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=unregisterHelpID&unscoped_q=unregisterHelpID">[search for examples]</a>

