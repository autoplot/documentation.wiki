# org.das2.jythoncompletion.nbadapt.Utilities
Utilities( )


***
<a name="getIdentifierBlock"></a>
# getIdentifierBlock
getIdentifierBlock( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> offset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get the identifier around the given position or null if there's no identifier
 around the given position. The identifier is not verified against SyntaxSupport.isIdentifier().

### Parameters:
c - JTextComponent to work on
<br>offset - position in document - usually the caret.getDot()

### Returns:
the block (starting and ending position) enclosing the identifier
 or null if no identifier was found
 
 from NETBEANS/libsrc/org/netbeans/editor/Utilities.java

<a href="https://github.com/autoplot/dev/search?q=getIdentifierBlock&unscoped_q=getIdentifierBlock">[search for examples]</a>

getIdentifierBlock( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/nbadapt/BaseDocument.html">org.das2.jythoncompletion.nbadapt.BaseDocument</a> doc, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> pos ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="isMac"></a>
# isMac
isMac(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

from NETBEANS/openide/util/src/org/openide/util/Utilities.java

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isMac&unscoped_q=isMac">[search for examples]</a>

***
<a name="openBrowser"></a>
# openBrowser
openBrowser( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

open the URL in a browser.   Borrowed from http://www.centerkey.com/java/browser/.

### Parameters:
url - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=openBrowser&unscoped_q=openBrowser">[search for examples]</a>

