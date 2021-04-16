# org.autoplot.datasource.RecentComboBoxdecorate a comboBox so that it remembers recent entries.  This listens for ActionEvents from a JComboBox
 and adds valid items to its droplist.  The recent entries are stored in the bookmarks folder in the file
 "recent.PREF.txt" where PREF is a string assigned to this object identifying the theme, such as "timerange".
 Specifically, the event is validated and recorded into the file, then the file is loaded, sorted and saved
 again.
RecentComboBox( )


***
<a name="PREF_NODE_TIMERANGE"></a>
# PREF_NODE_TIMERANGE



***
<a name="actionPerformed"></a>
# actionPerformed
actionPerformed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a ActionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=actionPerformed&unscoped_q=actionPerformed">[search for examples]</a>

***
<a name="addToRecent"></a>
# addToRecent
addToRecent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the item to the list of recent entries.  This will reload the
 recent file, probably firing events.

### Parameters:
s - the item

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addToRecent&unscoped_q=addToRecent">[search for examples]</a>

addToRecent( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> reload ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getText"></a>
# getText
getText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the string value, which is also the getSelectedItem.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getText&unscoped_q=getText">[search for examples]</a>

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
<a name="setPreferenceNode"></a>
# setPreferenceNode
setPreferenceNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pref ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

associate the history with a file.  This should be called immediately after creating the object.

### Parameters:
pref - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPreferenceNode&unscoped_q=setPreferenceNode">[search for examples]</a>

***
<a name="setText"></a>
# setText
setText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

to make it easier to convert GUIs with JTextFields to RecentComboBoxes, setText is available.

### Parameters:
text - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setText&unscoped_q=setText">[search for examples]</a>

***
<a name="setVerifier"></a>
# setVerifier
setVerifier( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/InputVerifier.html">org.autoplot.datasource.InputVerifier</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

allow filtering of invalid entries so they aren't recorded in history.

### Parameters:
v - a InputVerifier

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setVerifier&unscoped_q=setVerifier">[search for examples]</a>

