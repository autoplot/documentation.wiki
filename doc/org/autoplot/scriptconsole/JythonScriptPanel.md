# org.autoplot.scriptconsole.JythonScriptPanelGUI for editing and running Jython scripts.
JythonScriptPanel( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a> selector )
Creates new form JythonScriptPanel

***
<a name="PROP_FILENAME"></a>
# PROP_FILENAME



***
<a name="PROP_DIRTY"></a>
# PROP_DIRTY



***
<a name="addMenuItem"></a>
# addMenuItem
addMenuItem( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenuItem.html">javax.swing.JMenuItem</a> menu ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the menu or menu item to the editor context menu.

### Parameters:
menu - a JMenuItem

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addMenuItem&unscoped_q=addMenuItem">[search for examples]</a>

***
<a name="getAnnotationsSupport"></a>
# getAnnotationsSupport
getAnnotationsSupport(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorAnnotationsSupport.html">org.autoplot.jythonsupport.ui.EditorAnnotationsSupport</a>

provide access to the annotations support, so that errors
 can be marked on the editor.  This may cause bugs as there
 are issues like ensuring the exception marked belongs to the code,
 and it should not be used without reservation.

### Returns:
the annotations support.

<a href="https://github.com/autoplot/dev/search?q=getAnnotationsSupport&unscoped_q=getAnnotationsSupport">[search for examples]</a>

***
<a name="getConsoleListener"></a>
# getConsoleListener
getConsoleListener(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionListener.html">java.awt.event.ActionListener</a>

return action listener listening for action commands containing source:linenum

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionListener.html">java.awt.event.ActionListener</a>


<a href="https://github.com/autoplot/dev/search?q=getConsoleListener&unscoped_q=getConsoleListener">[search for examples]</a>

***
<a name="getEditorPanel"></a>
# getEditorPanel
getEditorPanel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/ui/EditorTextPane.html">org.autoplot.jythonsupport.ui.EditorTextPane</a>

returns the editor

### Returns:
the editor

<a href="https://github.com/autoplot/dev/search?q=getEditorPanel&unscoped_q=getEditorPanel">[search for examples]</a>

***
<a name="getFilename"></a>
# getFilename
getFilename(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getFilename&unscoped_q=getFilename">[search for examples]</a>

***
<a name="getRunningScript"></a>
# getRunningScript
getRunningScript(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the name of the script that the panel is busy running, or null.
 When this is non-null, don't load other scripts.

### Returns:
null or the running script.

<a href="https://github.com/autoplot/dev/search?q=getRunningScript&unscoped_q=getRunningScript">[search for examples]</a>

***
<a name="getScrollPane"></a>
# getScrollPane
getScrollPane(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JScrollPane.html">javax.swing.JScrollPane</a>

returns the JScrollPane containing the editor so that special applications can control what's visible.

### Returns:
the JScrollPane containing the editor

<a href="https://github.com/autoplot/dev/search?q=getScrollPane&unscoped_q=getScrollPane">[search for examples]</a>

***
<a name="isDirty"></a>
# isDirty
isDirty(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDirty&unscoped_q=isDirty">[search for examples]</a>

***
<a name="loadExampleUri"></a>
# loadExampleUri
loadExampleUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

this downloads the URI and loads the local version into the editor.

### Parameters:
uri - the URI

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=loadExampleUri&unscoped_q=loadExampleUri">[search for examples]</a>

***
<a name="loadFile"></a>
# loadFile
loadFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

allow clients to tell this to load a file.

### Parameters:
file - the .jy or .jyds file.

### Returns:
false if the editor is dirty, true if the file is loaded.

<a href="https://github.com/autoplot/dev/search?q=loadFile&unscoped_q=loadFile">[search for examples]</a>

***
<a name="resetUndo"></a>
# resetUndo
resetUndo(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the undo history.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetUndo&unscoped_q=resetUndo">[search for examples]</a>

***
<a name="setDirty"></a>
# setDirty
setDirty( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> dirty ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the flag indicating the script has been modified.

### Parameters:
dirty - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDirty&unscoped_q=setDirty">[search for examples]</a>

***
<a name="setFilename"></a>
# setFilename
setFilename( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
filename - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFilename&unscoped_q=setFilename">[search for examples]</a>

***
<a name="setRunningScript"></a>
# setRunningScript
setRunningScript( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> f ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the current script that is running.  This will prevent 
 automatic loads from occurring.

### Parameters:
f - a File

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setRunningScript&unscoped_q=setRunningScript">[search for examples]</a>

