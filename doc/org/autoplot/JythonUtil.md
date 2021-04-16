# org.autoplot.JythonUtilUtilities for Jython functions, such as a standard way to initialize
 an interpreter and invoke a script asynchronously.  See also 1310.
 TODO: this needs review, since the autoplot.py was added to the imports.
JythonUtil( )


***
<a name="createInterpreter"></a>
# createInterpreter
createInterpreter( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> appContext, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sandbox ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/InteractiveInterpreter.html">InteractiveInterpreter</a>

create an interpreter object configured for Autoplot contexts:
 <ul>
   <li> QDataSets are wrapped so that operators are overloaded.
   <li> a standard set of names are imported.
 </ul>

### Parameters:
appContext - load in additional symbols that make sense in application context.
<br>sandbox - limit symbols to safe symbols for server.

### Returns:
PythonInterpreter ready for commands.

<a href="https://github.com/autoplot/dev/search?q=createInterpreter&unscoped_q=createInterpreter">[search for examples]</a>

createInterpreter( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> appContext, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sandbox, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/InteractiveInterpreter.html">InteractiveInterpreter</a><br>
***
<a name="invokeScript20181217"></a>
# invokeScript20181217
invokeScript20181217( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> fparams, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Invoke the script on the current thread.

### Parameters:
uri - the URI, providing pwd.
<br>file - null or the file to use.
<br>dom - the application
<br>fparams - parameters to pass into the script.
<br>mon - feedback monitor for the thread.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=invokeScript20181217&unscoped_q=invokeScript20181217">[search for examples]</a>

***
<a name="invokeScriptNow"></a>
# invokeScriptNow
invokeScriptNow( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> environ, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Do a search for the number of places where JythonUtil.createInterpreter
 is called and it should be clear that there's a need for one code that
 does this.  There probably is one such code, but I can't find it right 
 now.

### Parameters:
environ - a java.util.Map
<br>file - a File

### Returns:
void (returns nothing)

### See Also:
<a href='#runScript'>runScript(org.autoplot.ApplicationModel, java.lang.String, java.lang.String[], java.lang.String)</a> which doesn't allow for control of the environ (and arbitrary parameters).<br>

<a href="https://github.com/autoplot/dev/search?q=invokeScriptNow&unscoped_q=invokeScriptNow">[search for examples]</a>

***
<a name="invokeScriptSoon"></a>
# <del>invokeScriptSoon</del>
Deprecated: use invokeScriptSoon with URI.
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> askParams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> vars, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> askParams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> askParams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/scriptconsole/JythonScriptPanel.html">org.autoplot.scriptconsole.JythonScriptPanel</a> scriptPanel, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> askParams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/scriptconsole/JythonScriptPanel.html">org.autoplot.scriptconsole.JythonScriptPanel</a> scriptPanel, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
invokeScriptSoon( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> askParams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/scriptconsole/JythonScriptPanel.html">org.autoplot.scriptconsole.JythonScriptPanel</a> scriptPanel, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="runScript"></a>
# runScript
runScript( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> argv, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pwd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Run the script in the input stream.

### Parameters:
dom - provides the dom to the environment.
<br>in - stream containing script. This will be left open.
<br>name - the name of the file for human reference, or null.
<br>argv - parameters passed into the script, each should be name=value, or positional.  The name of the script should not be the zeroth element.
<br>pwd - the present working directory, if available.  Note this is a String because pwd can be a remote folder.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=runScript&unscoped_q=runScript">[search for examples]</a>

***
<a name="showScriptDialog"></a>
# showScriptDialog
showScriptDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> fparams, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> makeTool, <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> resourceUri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

show the script and the variables (like we have always done with jyds scripts), and offer to run the script.

### Parameters:
parent - parent GUI to follow
<br>env - a java.util.Map
<br>file - file containing the script.
<br>fparams - parameters for the script.
<br>makeTool - the dialog is always shown and the user can have the script installed as a tool.
<br>resourceUri - when the user decides to make a tool, we need the source location.

### Returns:
JOptionPane.OK_OPTION or JOptionPane.CANCEL_OPTION if the user cancels.

<a href="https://github.com/autoplot/dev/search?q=showScriptDialog&unscoped_q=showScriptDialog">[search for examples]</a>

