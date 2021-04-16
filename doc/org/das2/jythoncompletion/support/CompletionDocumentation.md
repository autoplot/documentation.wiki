# org.das2.jythoncompletion.support.CompletionDocumentationThe interface of an item that can be displayed in the documentation popup.
***
<a name="getGotoSourceAction"></a>
# getGotoSourceAction
getGotoSourceAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>

Returns an action that opens the item's source representation in the editor
 or <code>null</code> if the item has no source representation.

### Returns:
javax.swing.Action


<a href="https://github.com/autoplot/dev/search?q=getGotoSourceAction&unscoped_q=getGotoSourceAction">[search for examples]</a>

***
<a name="getText"></a>
# getText
getText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Returns a HTML text dispaleyd in the documentation popup.

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getText&unscoped_q=getText">[search for examples]</a>

***
<a name="getURL"></a>
# getURL
getURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

Returns a URL of the item's external representation that can be displayed
 in an external browser or <code>null</code> if the item has no external
 representation.

### Returns:
java.net.URL


<a href="https://github.com/autoplot/dev/search?q=getURL&unscoped_q=getURL">[search for examples]</a>

***
<a name="resolveLink"></a>
# resolveLink
resolveLink( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> link ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionDocumentation.html">org.das2.jythoncompletion.support.CompletionDocumentation</a>

Returns a documentation item representing an object linked from the item's 
 HTML text.

### Parameters:
link - a String

### Returns:
org.das2.jythoncompletion.support.CompletionDocumentation


<a href="https://github.com/autoplot/dev/search?q=resolveLink&unscoped_q=resolveLink">[search for examples]</a>

