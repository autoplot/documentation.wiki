# org.autoplot.jythonsupport.JythonUtilUtilities to support Jython scripting.
JythonUtil( )


***
<a name="EMPTY"></a>
# EMPTY



***
<a name="createInterpreter"></a>
# createInterpreter
createInterpreter( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> sandbox ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/InteractiveInterpreter.html">InteractiveInterpreter</a>

create an interpreter object configured for Autoplot contexts:
 <ul>
 <li> QDataSets are wrapped so that operators are overloaded.
 <li> a standard set of names are imported.
 </ul>
 This also adds things to the Jython search path (see
 getLocalJythonAutoplotLib) so imports will find them.

### Parameters:
sandbox - limit symbols to safe symbols for server.

### Returns:
PythonInterpreter ready for commands.

<a href="https://github.com/autoplot/dev/search?q=createInterpreter&unscoped_q=createInterpreter">[search for examples]</a>

***
<a name="describeScript"></a>
# describeScript
describeScript( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/JythonUtil/ScriptDescriptor.html">org.autoplot.jythonsupport.JythonUtil.ScriptDescriptor</a>

return the script description and arguments.

### Parameters:
script - the script Jython code.
<br>params - any operator-defined values.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/JythonUtil/ScriptDescriptor.html">org.autoplot.jythonsupport.JythonUtil.ScriptDescriptor</a>


<a href="https://github.com/autoplot/dev/search?q=describeScript&unscoped_q=describeScript">[search for examples]</a>

describeScript( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/JythonUtil/ScriptDescriptor.html">org.autoplot.jythonsupport.JythonUtil.ScriptDescriptor</a><br>
***
<a name="errorScriptDescriptor"></a>
# errorScriptDescriptor
errorScriptDescriptor( <a href="https://docs.oracle.com/javase/9/docs/api/PySyntaxError.html">PySyntaxError</a> ex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/jythonsupport/JythonUtil/ScriptDescriptor.html">org.autoplot.jythonsupport.JythonUtil.ScriptDescriptor</a>



### Parameters:
ex - a PySyntaxError

### Returns:
org.autoplot.jythonsupport.JythonUtil.ScriptDescriptor


<a href="https://github.com/autoplot/dev/search?q=errorScriptDescriptor&unscoped_q=errorScriptDescriptor">[search for examples]</a>

***
<a name="getDocumentation"></a>
# getDocumentation
getDocumentation( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

scrape through the script looking for documentation declarations returns
 an array, possibly containing:<ul>
 <li>LABEL few words
 <li>TITLE sentence
 <li>DESCRIPTION short paragraph
 </ul>
 This would originally look for lines like:<br>
 # TITLE: Text Recombinator<br>
 but this has been deprecated and scripts should use setScriptTitle 
 and setScriptDescription

### Parameters:
reader - a BufferedReader

### Returns:
the documentation found.

<a href="https://github.com/autoplot/dev/search?q=getDocumentation&unscoped_q=getDocumentation">[search for examples]</a>

***
<a name="getGetDataSet"></a>
# getGetDataSet
getGetDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return a list of the getDataSet calls, from index to simplified
 getDataSet call. Experimental--interface may change

### Parameters:
env - a java.util.Map
<br>script - a String
<br>params - a java.util.Map

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getGetDataSet&unscoped_q=getGetDataSet">[search for examples]</a>

***
<a name="getGetParams"></a>
# getGetParams
getGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

support for the old getGetParams. Note this closes the reader.

### Parameters:
reader - a Reader

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=getGetParams&unscoped_q=getGetParams">[search for examples]</a>

getGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
getGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
getGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> env, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="getLocals"></a>
# getLocals
getLocals( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html">java.io.BufferedReader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

scrape script for local variables, looking for assignments. The reader is
 closed after reading.

### Parameters:
reader - the source for the script. It is closed when the code
 executes properly.

### Returns:
a map of the local variable name to the line containing it.

<a href="https://github.com/autoplot/dev/search?q=getLocals&unscoped_q=getLocals">[search for examples]</a>

***
<a name="join"></a>
# join
join( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> list, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

join the array using the delimiter join( ['a','b'], '_' ) -> a_b Note
 Java 8 finally has a join, and this should be used when Java 8 is
 available.

### Parameters:
list - strings to join
<br>delim - a String

### Returns:
the joined string

<a href="https://github.com/autoplot/dev/search?q=join&unscoped_q=join">[search for examples]</a>

join( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> list, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="maybeQuoteString"></a>
# maybeQuoteString
maybeQuoteString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sval ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

put quotes around values that appear to be strings. We see if it's
 parsable as a double or the keyword True or False.

### Parameters:
sval - the string, for example "2015" "'2015'" or "2015-01-01"

### Returns:
2015, "'2015'", "'2015-01-01'"

<a href="https://github.com/autoplot/dev/search?q=maybeQuoteString&unscoped_q=maybeQuoteString">[search for examples]</a>

***
<a name="maybeUnquoteString"></a>
# maybeUnquoteString
maybeUnquoteString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> sval ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

pop off the quotes to get the text inside.

### Parameters:
sval - "'2015-01-01'"

### Returns:
"2015-01-01"

<a href="https://github.com/autoplot/dev/search?q=maybeUnquoteString&unscoped_q=maybeUnquoteString">[search for examples]</a>

***
<a name="pyDictionaryToMap"></a>
# pyDictionaryToMap
pyDictionaryToMap( <a href="https://docs.oracle.com/javase/9/docs/api/PyDictionary.html">PyDictionary</a> pd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

return a Java Map for a Jython dictionary.

### Parameters:
pd - a PyDictionary

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=pyDictionaryToMap&unscoped_q=pyDictionaryToMap">[search for examples]</a>

***
<a name="pythonLint"></a>
# pythonLint
pythonLint( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> errs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

check the script that it doesn't redefine symbol names like "str"

### Parameters:
uri - a URI
<br>errs - an empty list where the errors can be logged.

### Returns:
true if an err is suspected.

<a href="https://github.com/autoplot/dev/search?q=pythonLint&unscoped_q=pythonLint">[search for examples]</a>

pythonLint( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/LineNumberReader.html">java.io.LineNumberReader</a> reader, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> errs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a><br>
***
<a name="readScript"></a>
# readScript
readScript( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> reader ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

read all the lines of a script into a string. The reader will be closed.

### Parameters:
reader - a Reader

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=readScript&unscoped_q=readScript">[search for examples]</a>

***
<a name="removeSideEffects"></a>
# <del>removeSideEffects</del>
Deprecated: this should not be used, because newer codes use the
 fully-implemented Jython parser.
***
<a name="setParams"></a>
# setParams
setParams( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> paramsl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

put each parameter into the dictionary autoplot.params.

### Parameters:
interp - a PythonInterpreter
<br>paramsl - a java.util.Map

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParams&unscoped_q=setParams">[search for examples]</a>

***
<a name="setupInterp"></a>
# setupInterp
setupInterp( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pwd, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> resourceUri, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a> paramsl, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set up the interp variables scripts will often use, such as PWD and
 monitor.

### Parameters:
interp - a PythonInterpreter
<br>pwd - a String
<br>resourceUri - a String
<br>paramsl - a java.util.Map
<br>mon - a ProgressMonitor

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setupInterp&unscoped_q=setupInterp">[search for examples]</a>

***
<a name="showReadButNotAssigned"></a>
# showReadButNotAssigned
showReadButNotAssigned( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> appContext, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pwd ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return any node where a name is read but has not been assigned.  This is an
 error which would show when the code is run.

### Parameters:
script - the script code (not the filename).
<br>appContext - true if application codes are loaded
<br>pwd - null or the value of the working directory.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=showReadButNotAssigned&unscoped_q=showReadButNotAssigned">[search for examples]</a>

***
<a name="showUsage"></a>
# showUsage
showUsage( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> symbol ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

get the nodes where the symbol is used.

### Parameters:
script - the jython script which is parsed.
<br>symbol - the symbol to look for.

### Returns:
the AST nodes which contain location information.

<a href="https://github.com/autoplot/dev/search?q=showUsage&unscoped_q=showUsage">[search for examples]</a>

***
<a name="showWriteWithoutRead"></a>
# showWriteWithoutRead
showWriteWithoutRead( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return any node where a variable is assigned but then not later read.  This is 
 not an error, but is a nice way to flag suspicious code.

### Parameters:
script - the script code (not the filename).

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=showWriteWithoutRead&unscoped_q=showWriteWithoutRead">[search for examples]</a>

***
<a name="simplifyScriptToGetParams"></a>
# simplifyScriptToGetParams
simplifyScriptToGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ss, <a href="https://docs.oracle.com/javase/9/docs/api/stmtType.html">stmtType</a> stmts, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/HashSet.html">java.util.HashSet</a> variableNames, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> beginLine, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lastLine, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> depth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Extracts the parts of the program that get parameters or take a trivial
 amount of time to execute.  This may call itself recursively when if
 blocks are encountered. 
 
 This scans through, where acceptLine is the first line we'll accept
 to the currentLine, copying over script from acceptLine to currentLine.
 
 See test038 (https://jfaden.net/jenkins/job/autoplot-test038/)

### Parameters:
ss - the entire script, ss[0] is empty string so that ss[1] is the first line of the script.
<br>stmts - statements being processed.
<br>variableNames - variable names that have been resolved.
<br>beginLine - first line of the script being processed.
<br>lastLine - INCLUSIVE last line of the script being processed.
<br>depth - recursion depth, for debugging.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

### See Also:
<a href='SimplifyScriptSupport.md#simplifyScriptToGetCompletions'>SimplifyScriptSupport#simplifyScriptToGetCompletions(java.lang.String[], org.python.parser.ast.stmtType[], java.util.HashSet, int, int, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=simplifyScriptToGetParams&unscoped_q=simplifyScriptToGetParams">[search for examples]</a>

simplifyScriptToGetParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> addSort ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="splitCodeIntoLines"></a>
# splitCodeIntoLines
splitCodeIntoLines( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> zerothLine, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

one-stop place for splitting a script into lines for simplifyScriptToGetParams
 This was all motivated by a busy number of lineNumber-1's in the code
 that would handle the refactorings.

### Parameters:
zerothLine - the line to use for the first element in the array.
<br>script - a String

### Returns:
the script with the first line of the script in array[1].
### See Also:
<a href='#simplifyScriptToGetParams'>simplifyScriptToGetParams(java.lang.String[], org.python.parser.ast.stmtType[], java.util.HashSet, int, int, int)</a> <br>
<a href='SimplifyScriptSupport.md#simplifyScriptToGetCompletions'>SimplifyScriptSupport#simplifyScriptToGetCompletions(java.lang.String[], org.python.parser.ast.stmtType[], java.util.HashSet, int, int, int)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=splitCodeIntoLines&unscoped_q=splitCodeIntoLines">[search for examples]</a>

