# org.das2.beans.BeansUtilUtilities for JavaBeans conventions, allowing custom editors to be 
 used to edit JavaBeans with set/get properties.
BeansUtil( )


***
<a name="asAccessLevelBeanInfo"></a>
# asAccessLevelBeanInfo
asAccessLevelBeanInfo( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/BeanInfo.html">java.beans.BeanInfo</a> beanInfo, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> beanClass ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo.html">org.das2.beans.AccessLevelBeanInfo</a>

Returns an AccessLevelBeanInfo for the BeanInfo class, implementing the logic
 of how to handle implicit properties.

### Parameters:
beanInfo - a BeanInfo
<br>beanClass - a java.lang.Class

### Returns:
org.das2.beans.AccessLevelBeanInfo


<a href="https://github.com/autoplot/dev/search?q=asAccessLevelBeanInfo&unscoped_q=asAccessLevelBeanInfo">[search for examples]</a>

***
<a name="findEditor"></a>
# findEditor
findEditor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> propertyClass ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyEditor.html">java.beans.PropertyEditor</a>



### Parameters:
propertyClass - a java.lang.Class

### Returns:
java.beans.PropertyEditor


<a href="https://github.com/autoplot/dev/search?q=findEditor&unscoped_q=findEditor">[search for examples]</a>

***
<a name="getBeanInfo"></a>
# getBeanInfo
getBeanInfo( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/BeanInfo.html">java.beans.BeanInfo</a>



### Parameters:
c - a java.lang.Class

### Returns:
java.beans.BeanInfo


<a href="https://github.com/autoplot/dev/search?q=getBeanInfo&unscoped_q=getBeanInfo">[search for examples]</a>

***
<a name="getEditor"></a>
# getEditor
getEditor( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyEditor.html">java.beans.PropertyEditor</a>

One-stop place to get the editor for the given propertyDescriptor.

### Parameters:
pd - the property descriptor

### Returns:
the editor

<a href="https://github.com/autoplot/dev/search?q=getEditor&unscoped_q=getEditor">[search for examples]</a>

***
<a name="getPropertyDescriptors"></a>
# getPropertyDescriptors
getPropertyDescriptors( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a>

Use reflection to get a list of all the property names for the class.
 The properties are returned in the order specified, and put inherited properties
 at the end of the list.  Implement the include/exclude logic.  
 
 This will not return write-only descriptors!!!

### Parameters:
c - a java.lang.Class

### Returns:
java.beans.PropertyDescriptor[]


<a href="https://github.com/autoplot/dev/search?q=getPropertyDescriptors&unscoped_q=getPropertyDescriptors">[search for examples]</a>

***
<a name="getPropertyNames"></a>
# getPropertyNames
getPropertyNames( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a> propertyList ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
propertyList - a java.beans.PropertyDescriptor[]

### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=getPropertyNames&unscoped_q=getPropertyNames">[search for examples]</a>

getPropertyNames( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="registerEditor"></a>
# registerEditor
registerEditor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> beanClass, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> editorClass ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

see BeanBindingDemo2.java

### Parameters:
beanClass - the bean class, e.g. Datum.class
<br>editorClass - the editor class, e.g. DatumEditor.class

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=registerEditor&unscoped_q=registerEditor">[search for examples]</a>

