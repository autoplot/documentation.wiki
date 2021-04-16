# org.autoplot.dom.BindingSupportIt is apparent that the overhead of BeansBinding is so great that a lightweight
 binding engine would dramatically improve performance.  This encapsulates.
***
<a name="toStringConverter"></a>
# toStringConverter

converter for objects which have a toString/parse pair.  This works for:
 <ul>
 <li>DatumRange
 <li>Datum
 <li>Color
 </ul>
 The convertForward method captures the class of the object.

***
<a name="bind"></a>
# bind
bind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> srcProp, Object dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp, <a href="https://docs.oracle.com/javase/9/docs/api/Converter.html">Converter</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

bind the two object properties together using a lightweight binding (introspection and
 property change listener, rather than beans binding.

### Parameters:
src - a DomNode
<br>srcProp - name of the property, which may not refer to a path (a.b.c)
<br>dst - a Object
<br>dstProp - name of the property, which may not refer to a path (a.b.c)
<br>c - bean converter for converting the property.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=bind&unscoped_q=bind">[search for examples]</a>

***
<a name="capitalize"></a>
# capitalize
capitalize( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
name - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=capitalize&unscoped_q=capitalize">[search for examples]</a>

***
<a name="isBound"></a>
# isBound
isBound( Object node, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the object is bound to something.  Note this is 
 beyond the vap bindings, and includes the bindings used to implement
 features like TimeSeriesBrowse.

### Parameters:
node - the dom node.
<br>property - the property name.

### Returns:
true if a binding is found.

<a href="https://github.com/autoplot/dev/search?q=isBound&unscoped_q=isBound">[search for examples]</a>

***
<a name="printStatus"></a>
# printStatus
printStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

print the status of all the bindings.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=printStatus&unscoped_q=printStatus">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="totalBindings"></a>
# totalBindings
totalBindings(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the total number of bindings implemented in this facility.
 This was introduced to aid in debugging, when trying to identify memory 
 leaks.  https://sourceforge.net/p/autoplot/bugs/1362/

### Returns:
the total number of bindings implemented in this facility.

<a href="https://github.com/autoplot/dev/search?q=totalBindings&unscoped_q=totalBindings">[search for examples]</a>

***
<a name="unbind"></a>
# unbind
unbind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> master ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
master - a DomNode

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=unbind&unscoped_q=unbind">[search for examples]</a>

unbind( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/DomNode.html">org.autoplot.dom.DomNode</a> master, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> property, Object dst, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> dstProp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
