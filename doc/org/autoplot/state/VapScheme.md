# org.autoplot.state.VapSchemeinterface allowing for handling forward compatibility.  This is really
 simplified, and really only serves to rename properties.  (By design it should
 handle more complex transformations, but this didn't work, and we use xslt
 instead.)
***
<a name="addUnresolvedProperty"></a>
# addUnresolvedProperty
addUnresolvedProperty( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Exception.html">java.lang.Exception</a> exception ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
element - a Element
<br>node - a DomNode
<br>exception - a Exception

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addUnresolvedProperty&unscoped_q=addUnresolvedProperty">[search for examples]</a>

***
<a name="describeUnresolved"></a>
# describeUnresolved
describeUnresolved(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=describeUnresolved&unscoped_q=describeUnresolved">[search for examples]</a>

***
<a name="getClass"></a>
# getClass
getClass( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a>



### Parameters:
name - a String

### Returns:
java.lang.Class


<a href="https://github.com/autoplot/dev/search?q=getClass&unscoped_q=getClass">[search for examples]</a>

***
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

***
<a name="getName"></a>
# getName
getName( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
clas - a java.lang.Class

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getName&unscoped_q=getName">[search for examples]</a>

***
<a name="resolveProperty"></a>
# resolveProperty
resolveProperty( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> node ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
element - a Element
<br>node - a DomNode

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=resolveProperty&unscoped_q=resolveProperty">[search for examples]</a>

