# org.das2.dasml.CommandBlockEditor
CommandBlockEditor( )
Creates a new instance of CommandBlockEditor

***
<a name="addCellEditorListener"></a>
# addCellEditorListener
addCellEditorListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/CellEditorListener.html">javax.swing.event.CellEditorListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a CellEditorListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addCellEditorListener&unscoped_q=addCellEditorListener">[search for examples]</a>

***
<a name="cancelCellEditing"></a>
# cancelCellEditing
cancelCellEditing(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cancelCellEditing&unscoped_q=cancelCellEditing">[search for examples]</a>

***
<a name="getAsText"></a>
# getAsText
getAsText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Gets the property value as text.

### Returns:
The property value as a human editable string.
 <p>   Returns null if the value can't be expressed as an editable string.
 <p>   If a non-null value is returned, then the PropertyEditor should
 	     be prepared to parse that string back in setAsText().

<a href="https://github.com/autoplot/dev/search?q=getAsText&unscoped_q=getAsText">[search for examples]</a>

***
<a name="getCellEditorValue"></a>
# getCellEditorValue
getCellEditorValue(  ) &rarr; Object



### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getCellEditorValue&unscoped_q=getCellEditorValue">[search for examples]</a>

***
<a name="getCommandBlock"></a>
# getCommandBlock
getCommandBlock(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/CommandBlock.html">org.das2.dasml.CommandBlock</a>



### Returns:
org.das2.dasml.CommandBlock


<a href="https://github.com/autoplot/dev/search?q=getCommandBlock&unscoped_q=getCommandBlock">[search for examples]</a>

***
<a name="getCustomEditor"></a>
# getCustomEditor
getCustomEditor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a>

A PropertyEditor may choose to make available a full custom Component
 that edits its property value.  It is the responsibility of the
 PropertyEditor to hook itself up to its editor Component itself and
 to report property value changes by firing a PropertyChange event.
 <P>
 The higher-level code that calls getCustomEditor may either embed
 the Component in some larger property sheet, or it may put it in
 its own individual dialog, or ...

### Returns:
A java.awt.Component that will allow a human to directly
      edit the current property value.  May be null if this is
 	    not supported.

<a href="https://github.com/autoplot/dev/search?q=getCustomEditor&unscoped_q=getCustomEditor">[search for examples]</a>

***
<a name="getJavaInitializationString"></a>
# getJavaInitializationString
getJavaInitializationString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

This method is intended for use when generating Java code to set
 the value of the property.  It should return a fragment of Java code
 that can be used to initialize a variable with the current property
 value.
 <p>
 Example results are "2", "new Color(127,127,34)", "Color.orange", etc.

### Returns:
A fragment of Java code representing an initializer for the
   	current value.

<a href="https://github.com/autoplot/dev/search?q=getJavaInitializationString&unscoped_q=getJavaInitializationString">[search for examples]</a>

***
<a name="getTableCellEditorComponent"></a>
# getTableCellEditorComponent
getTableCellEditorComponent( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JTable.html">javax.swing.JTable</a> table, Object value, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> isSelected, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> row, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> column ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a>



### Parameters:
table - a JTable
<br>value - a Object
<br>isSelected - a boolean
<br>row - a int
<br>column - a int

### Returns:
java.awt.Component


<a href="https://github.com/autoplot/dev/search?q=getTableCellEditorComponent&unscoped_q=getTableCellEditorComponent">[search for examples]</a>

***
<a name="getTags"></a>
# getTags
getTags(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

If the property value must be one of a set of known tagged values,
 then this method should return an array of the tags.  This can
 be used to represent (for example) enum values.  If a PropertyEditor
 supports tags, then it should support the use of setAsText with
 a tag value as a way of setting the value and the use of getAsText
 to identify the current value.

### Returns:
The tag values for this property.  May be null if this
   property cannot be represented as a tagged value.

<a href="https://github.com/autoplot/dev/search?q=getTags&unscoped_q=getTags">[search for examples]</a>

***
<a name="getValue"></a>
# getValue
getValue(  ) &rarr; Object

Gets the property value.

### Returns:
The value of the property.  Primitive types such as "int" will
 be wrapped as the corresponding object type such as "java.lang.Integer".

<a href="https://github.com/autoplot/dev/search?q=getValue&unscoped_q=getValue">[search for examples]</a>

***
<a name="isCellEditable"></a>
# isCellEditable
isCellEditable( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/EventObject.html">java.util.EventObject</a> anEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
anEvent - a EventObject

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCellEditable&unscoped_q=isCellEditable">[search for examples]</a>

***
<a name="isPaintable"></a>
# isPaintable
isPaintable(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Determines whether this property editor is paintable.

### Returns:
True if the class will honor the paintValue method.

<a href="https://github.com/autoplot/dev/search?q=isPaintable&unscoped_q=isPaintable">[search for examples]</a>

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
<a name="paintValue"></a>
# paintValue
paintValue( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Graphics.html">java.awt.Graphics</a> gfx, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Rectangle.html">java.awt.Rectangle</a> box ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Paint a representation of the value into a given area of screen
 real estate.  Note that the propertyEditor is responsible for doing
 its own clipping so that it fits into the given rectangle.
 <p>
 If the PropertyEditor doesn't honor paint requests (see isPaintable)
 this method should be a silent noop.
 <p>
 The given Graphics object will have the default font, color, etc of
 the parent container.  The PropertyEditor may change graphics attributes
 such as font and color and doesn't need to restore the old values.

### Parameters:
gfx - Graphics object to paint into.
<br>box - Rectangle within graphics object into which we should paint.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=paintValue&unscoped_q=paintValue">[search for examples]</a>

***
<a name="removeCellEditorListener"></a>
# removeCellEditorListener
removeCellEditorListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/CellEditorListener.html">javax.swing.event.CellEditorListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a CellEditorListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeCellEditorListener&unscoped_q=removeCellEditorListener">[search for examples]</a>

***
<a name="setAsText"></a>
# setAsText
setAsText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the property value by parsing a given String.  May raise
 java.lang.IllegalArgumentException if either the String is
 badly formatted or if this kind of property can't be expressed
 as text.

### Parameters:
text - The string to be parsed.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAsText&unscoped_q=setAsText">[search for examples]</a>

***
<a name="setCommandBlock"></a>
# setCommandBlock
setCommandBlock( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dasml/CommandBlock.html">org.das2.dasml.CommandBlock</a> commandBlock ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
commandBlock - a CommandBlock

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setCommandBlock&unscoped_q=setCommandBlock">[search for examples]</a>

***
<a name="setValue"></a>
# setValue
setValue( Object value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set (or change) the object that is to be edited.  Primitive types such
 as "int" must be wrapped as the corresponding object type such as
 "java.lang.Integer".

### Parameters:
value - The new target object to be edited.  Note that this
     object should not be modified by the PropertyEditor, rather
     the PropertyEditor should create a new object to hold any
     modified value.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setValue&unscoped_q=setValue">[search for examples]</a>

***
<a name="shouldSelectCell"></a>
# shouldSelectCell
shouldSelectCell( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/EventObject.html">java.util.EventObject</a> anEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
anEvent - a EventObject

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=shouldSelectCell&unscoped_q=shouldSelectCell">[search for examples]</a>

***
<a name="showDialog"></a>
# showDialog
showDialog(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showDialog&unscoped_q=showDialog">[search for examples]</a>

***
<a name="stopCellEditing"></a>
# stopCellEditing
stopCellEditing(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=stopCellEditing&unscoped_q=stopCellEditing">[search for examples]</a>

***
<a name="supportsCustomEditor"></a>
# supportsCustomEditor
supportsCustomEditor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Determines whether this property editor supports a custom editor.

### Returns:
True if the propertyEditor can provide a custom editor.

<a href="https://github.com/autoplot/dev/search?q=supportsCustomEditor&unscoped_q=supportsCustomEditor">[search for examples]</a>

