# org.das2.jythoncompletion.ui.CompletionImplImplementation of the completion processing.
 The visual related processing is done in AWT thread together
 with completion providers invocation and result set sorting.
 <br>
 The only thing that can be done outside of the AWT
 is hiding of the completion/documentation/tooltip.

 <p>
 The completion providers typically reschedule computation intensive
 collecting of their result set into an extra thread to keep the GUI responsive.
***
<a name="caretUpdate"></a>
# caretUpdate
caretUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/CaretEvent.html">javax.swing.event.CaretEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a CaretEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=caretUpdate&unscoped_q=caretUpdate">[search for examples]</a>

***
<a name="changedUpdate"></a>
# changedUpdate
changedUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/DocumentEvent.html">javax.swing.event.DocumentEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a DocumentEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=changedUpdate&unscoped_q=changedUpdate">[search for examples]</a>

***
<a name="createTestResultSet"></a>
# createTestResultSet
createTestResultSet( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionTask.html">org.das2.jythoncompletion.support.CompletionTask</a> task, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> queryType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/ui/CompletionResultSetImpl.html">org.das2.jythoncompletion.ui.CompletionResultSetImpl</a>



### Parameters:
task - a CompletionTask
<br>queryType - a int

### Returns:
org.das2.jythoncompletion.ui.CompletionResultSetImpl


<a href="https://github.com/autoplot/dev/search?q=createTestResultSet&unscoped_q=createTestResultSet">[search for examples]</a>

***
<a name="focusGained"></a>
# focusGained
focusGained( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/FocusEvent.html">java.awt.event.FocusEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a FocusEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=focusGained&unscoped_q=focusGained">[search for examples]</a>

***
<a name="focusLost"></a>
# focusLost
focusLost( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/FocusEvent.html">java.awt.event.FocusEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a FocusEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=focusLost&unscoped_q=focusLost">[search for examples]</a>

***
<a name="get"></a>
# get
get(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/ui/CompletionImpl.html">org.das2.jythoncompletion.ui.CompletionImpl</a>



### Returns:
org.das2.jythoncompletion.ui.CompletionImpl


<a href="https://github.com/autoplot/dev/search?q=get&unscoped_q=get">[search for examples]</a>

***
<a name="hideAll"></a>
# hideAll
hideAll(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=hideAll&unscoped_q=hideAll">[search for examples]</a>

***
<a name="hideCompletion"></a>
# hideCompletion
hideCompletion(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

May be called from any thread. The UI changes will be rescheduled into AWT.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hideCompletion&unscoped_q=hideCompletion">[search for examples]</a>

hideCompletion( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> completionOnly ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="hideDocumentation"></a>
# hideDocumentation
hideDocumentation(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

May be called from any thread. The UI changes will be rescheduled into AWT.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hideDocumentation&unscoped_q=hideDocumentation">[search for examples]</a>

***
<a name="hideToolTip"></a>
# hideToolTip
hideToolTip(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

May be called from any thread. The UI changes will be rescheduled into AWT.

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=hideToolTip&unscoped_q=hideToolTip">[search for examples]</a>

***
<a name="insertUpdate"></a>
# insertUpdate
insertUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/DocumentEvent.html">javax.swing.event.DocumentEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a DocumentEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=insertUpdate&unscoped_q=insertUpdate">[search for examples]</a>

***
<a name="keyPressed"></a>
# keyPressed
keyPressed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyPressed&unscoped_q=keyPressed">[search for examples]</a>

***
<a name="keyReleased"></a>
# keyReleased
keyReleased( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyReleased&unscoped_q=keyReleased">[search for examples]</a>

***
<a name="keyTyped"></a>
# keyTyped
keyTyped( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/KeyEvent.html">java.awt.event.KeyEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a KeyEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keyTyped&unscoped_q=keyTyped">[search for examples]</a>

***
<a name="mouseClicked"></a>
# mouseClicked
mouseClicked( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/MouseEvent.html">java.awt.event.MouseEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a MouseEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mouseClicked&unscoped_q=mouseClicked">[search for examples]</a>

***
<a name="propertyChange"></a>
# propertyChange
propertyChange( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeEvent.html">java.beans.PropertyChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Expected to be called from the AWT only.

### Parameters:
e - a PropertyChangeEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=propertyChange&unscoped_q=propertyChange">[search for examples]</a>

***
<a name="removeUpdate"></a>
# removeUpdate
removeUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/DocumentEvent.html">javax.swing.event.DocumentEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a DocumentEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeUpdate&unscoped_q=removeUpdate">[search for examples]</a>

***
<a name="setTabIsCompletion"></a>
# setTabIsCompletion
setTabIsCompletion( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTabIsCompletion&unscoped_q=setTabIsCompletion">[search for examples]</a>

***
<a name="showCompletion"></a>
# showCompletion
showCompletion(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

May be called from any thread but it will be rescheduled into AWT.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showCompletion&unscoped_q=showCompletion">[search for examples]</a>

***
<a name="showDocumentation"></a>
# showDocumentation
showDocumentation(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

May be called from any thread but it will be rescheduled into AWT.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showDocumentation&unscoped_q=showDocumentation">[search for examples]</a>

***
<a name="showToolTip"></a>
# showToolTip
showToolTip(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

May be called from any thread but it will be rescheduled into AWT.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showToolTip&unscoped_q=showToolTip">[search for examples]</a>

***
<a name="startPopup"></a>
# startPopup
startPopup( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> component ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
component - a JTextComponent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=startPopup&unscoped_q=startPopup">[search for examples]</a>

***
<a name="valueChanged"></a>
# valueChanged
valueChanged( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListSelectionEvent.html">javax.swing.event.ListSelectionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Called from AWT when selection in the completion list pane changes.

### Parameters:
e - a ListSelectionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=valueChanged&unscoped_q=valueChanged">[search for examples]</a>

