# org.das2.beans.AccessLevelBeanInfoThis class is designed to implement access levels for bean properties.
 The system property "edu.uiowa.physics.das.beans.AccessLevelBeanInfo.AccessLevel" will
 determine the access level of the bean.  The access levels that are currently supported
 are "ALL" and "END_USER".  The access level must be set prior to this class being loaded.
***
<a name="getAccessLevel"></a>
# getAccessLevel
getAccessLevel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a>

Returns the access level for AccessLevelBeanInfo objects.

### Returns:
org.das2.beans.AccessLevelBeanInfo.AccessLevel


<a href="https://github.com/autoplot/dev/search?q=getAccessLevel&unscoped_q=getAccessLevel">[search for examples]</a>

***
<a name="getBeanDescriptor"></a>
# getBeanDescriptor
getBeanDescriptor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/BeanDescriptor.html">java.beans.BeanDescriptor</a>

get the descriptor for the class.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/BeanDescriptor.html">java.beans.BeanDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=getBeanDescriptor&unscoped_q=getBeanDescriptor">[search for examples]</a>

***
<a name="getLock"></a>
# getLock
getLock(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getLock&unscoped_q=getLock">[search for examples]</a>

***
<a name="getProperty"></a>
# getProperty
getProperty( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/Property.html">org.das2.beans.AccessLevelBeanInfo.Property</a>

get the Property for the PropertyDescriptor.

### Parameters:
pd - a PropertyDescriptor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/Property.html">org.das2.beans.AccessLevelBeanInfo.Property</a>


<a href="https://github.com/autoplot/dev/search?q=getProperty&unscoped_q=getProperty">[search for examples]</a>

***
<a name="getPropertyDescriptors"></a>
# getPropertyDescriptors
getPropertyDescriptors( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/PersistenceLevel.html">org.das2.beans.AccessLevelBeanInfo.PersistenceLevel</a> persistenceLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a>

convenient method that only returns the descriptors for the specified persistence level.
 Also implements the property inheritance.

### Parameters:
persistenceLevel - a AccessLevelBeanInfo.PersistenceLevel

### Returns:
java.beans.PropertyDescriptor[]


<a href="https://github.com/autoplot/dev/search?q=getPropertyDescriptors&unscoped_q=getPropertyDescriptors">[search for examples]</a>

getPropertyDescriptors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyDescriptor.html">java.beans.PropertyDescriptor</a><br>
***
<a name="setAccessLevel"></a>
# setAccessLevel
setAccessLevel( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/beans/AccessLevelBeanInfo/AccessLevel.html">org.das2.beans.AccessLevelBeanInfo.AccessLevel</a> level ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Sets the access level for AccessLevelBeanInfo objects.

### Parameters:
level - a AccessLevelBeanInfo.AccessLevel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAccessLevel&unscoped_q=setAccessLevel">[search for examples]</a>

