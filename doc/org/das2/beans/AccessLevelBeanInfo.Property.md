# org.das2.beans.AccessLevelBeanInfo.PropertyAccessLevelBeanInfo.Property is a helper class for subclasses of
 AccessLevelBeanInfo to specify a list of properties in a way that
 is independant of the underlying Bean/PropertyDescriptor implementation.
Property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a> level, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/PersistenceLevel.html">org.das2.beans.AccessLevelBeanInfo.PersistenceLevel</a> persistenceLevel, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> getter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> setter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> editor )
Creates a new Property object.

Property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a> level, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> getter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> setter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> editor )
Creates a new Property object.

Property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a> level, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/PersistenceLevel.html">org.das2.beans.AccessLevelBeanInfo.PersistenceLevel</a> persistenceLevel, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> getter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> setter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> igetter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> isetter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> editor )
Creates a new Property object that is indexed.

Property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a> level, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> getter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> setter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> igetter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> isetter, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> editor )
Creates a new Property object that is indexed.

***
<a name="getLevel"></a>
# getLevel
getLevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a>

Returns the access level for this property

### Returns:
org.das2.beans.AccessLevelBeanInfo.AccessLevel


<a href="https://github.com/autoplot/dev/search?q=getLevel&unscoped_q=getLevel">[search for examples]</a>

***
<a name="getPersistenceLevel"></a>
# getPersistenceLevel
getPersistenceLevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/PersistenceLevel.html">org.das2.beans.AccessLevelBeanInfo.PersistenceLevel</a>



### Returns:
org.das2.beans.AccessLevelBeanInfo.PersistenceLevel


<a href="https://github.com/autoplot/dev/search?q=getPersistenceLevel&unscoped_q=getPersistenceLevel">[search for examples]</a>

***
<a name="getPropertyDescriptor"></a>
# getPropertyDescriptor
getPropertyDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> beanClass ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a>

Returns a PropertyDescriptor for this property that is associated
 with the specified bean class.

### Parameters:
beanClass - a java.lang.Class

### Returns:
java.beans.PropertyDescriptor


<a href="https://github.com/autoplot/dev/search?q=getPropertyDescriptor&unscoped_q=getPropertyDescriptor">[search for examples]</a>

