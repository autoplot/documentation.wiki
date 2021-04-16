# org.das2.components.propertyeditor.PropertyEditorThis class implements a Hierarchical property editor
PropertyEditor( Object bean )
create a PropertyEditor for the bean.

***
<a name="MULTIPLE"></a>
# MULTIPLE



***
<a name="addSaveAction"></a>
# addSaveAction
addSaveAction( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/AbstractAction.html">javax.swing.AbstractAction</a> abstractAction ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add a save button, and perform the given action.

### Parameters:
abstractAction - the action to perform.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addSaveAction&unscoped_q=addSaveAction">[search for examples]</a>

***
<a name="createPeersEditor"></a>
# createPeersEditor
createPeersEditor( Object leader, Object peers ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/components/propertyeditor/PropertyEditor.html">org.das2.components.propertyeditor.PropertyEditor</a>

create a PropertyEditor when we are editing several beans at once.

### Parameters:
leader - the leader bean, which is used to get settings for all components.
<br>peers - the peers, which must all be instances of the leader's class.

### Returns:
a PropertyEditor for editing several beans at once.

<a href="https://github.com/autoplot/dev/search?q=createPeersEditor&unscoped_q=createPeersEditor">[search for examples]</a>

***
<a name="doLayout"></a>
# doLayout
doLayout(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=doLayout&unscoped_q=doLayout">[search for examples]</a>

***
<a name="getDialog"></a>
# getDialog
getDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JDialog.html">javax.swing.JDialog</a>

allow clients to get at the dialog so it can be positioned.

### Parameters:
c - parent, if initializing.

### Returns:
the dialog.

<a href="https://github.com/autoplot/dev/search?q=getDialog&unscoped_q=getDialog">[search for examples]</a>

***
<a name="getListenForExternalChanges"></a>
# getListenForExternalChanges
getListenForExternalChanges(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getListenForExternalChanges&unscoped_q=getListenForExternalChanges">[search for examples]</a>

***
<a name="isBean"></a>
# isBean
isBean( Object lbean ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the object is a Java Bean that fires property change events.
 This checks to see if listeners can be registered.

### Parameters:
lbean - an object which may be a bean

### Returns:
true if the object has an addPropertyChangeListener method.

<a href="https://github.com/autoplot/dev/search?q=isBean&unscoped_q=isBean">[search for examples]</a>

***
<a name="refresh"></a>
# refresh
refresh(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

request a refresh, the same as if the "refresh" button was pressed.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=refresh&unscoped_q=refresh">[search for examples]</a>

***
<a name="setListenForExternalChanges"></a>
# setListenForExternalChanges
setListenForExternalChanges( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
v - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setListenForExternalChanges&unscoped_q=setListenForExternalChanges">[search for examples]</a>

***
<a name="showDialog"></a>
# showDialog
showDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
c - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showDialog&unscoped_q=showDialog">[search for examples]</a>

showDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a> icon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="showModalDialog"></a>
# showModalDialog
showModalDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
c - a Component

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showModalDialog&unscoped_q=showModalDialog">[search for examples]</a>

