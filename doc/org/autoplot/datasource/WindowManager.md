# org.autoplot.datasource.WindowManagerKeep track of window positions.  Windows should be passed by this class
 before they are realized, and the name property of the dialog will be 
 used to look up the last size and position.  When the window has a parent,
 the position is stored relative to the parent.  Finally when a window
 is dismissed, this class should be called again so that the 
 position is kept.
WindowManager( )


***
<a name="YES_NO_CANCEL_OPTION"></a>
# YES_NO_CANCEL_OPTION



***
<a name="OK_CANCEL_OPTION"></a>
# OK_CANCEL_OPTION



***
<a name="CANCEL_OPTION"></a>
# CANCEL_OPTION



***
<a name="OK_OPTION"></a>
# OK_OPTION



***
<a name="NO_OPTION"></a>
# NO_OPTION



***
<a name="YES_OPTION"></a>
# YES_OPTION



***
<a name="getInstance"></a>
# getInstance
getInstance(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/WindowManager.html">org.autoplot.datasource.WindowManager</a>



### Returns:
org.autoplot.datasource.WindowManager


<a href="https://github.com/autoplot/dev/search?q=getInstance&unscoped_q=getInstance">[search for examples]</a>

***
<a name="recallWindowSizePosition"></a>
# recallWindowSizePosition
recallWindowSizePosition( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Window.html">java.awt.Window</a> window ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

call this before the window.

### Parameters:
window - the window.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=recallWindowSizePosition&unscoped_q=recallWindowSizePosition">[search for examples]</a>

***
<a name="recordWindowSizePosition"></a>
# recordWindowSizePosition
recordWindowSizePosition( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Window.html">java.awt.Window</a> window ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

record the final position of the dialog.  This will store the 
 position in the Java prefs manager for this class.

### Parameters:
window - the window

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=recordWindowSizePosition&unscoped_q=recordWindowSizePosition">[search for examples]</a>

***
<a name="showConfirmDialog"></a>
# showConfirmDialog
showConfirmDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, Object omessage, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> optionType, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> messageType, <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Icon.html">javax.swing.Icon</a> icon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

TODO: this will show the icon.

### Parameters:
parent - a Component
<br>omessage - a Object
<br>title - a String
<br>optionType - a int
<br>messageType - a int
<br>icon - a Icon

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=showConfirmDialog&unscoped_q=showConfirmDialog">[search for examples]</a>

showConfirmDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, Object omessage, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> optionType ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="showModalDialog"></a>
# showModalDialog
showModalDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Dialog.html">java.awt.Dialog</a> dia ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

convenient method for showing dialog which is modal.

### Parameters:
dia - the dialog that is set to be modal.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=showModalDialog&unscoped_q=showModalDialog">[search for examples]</a>

