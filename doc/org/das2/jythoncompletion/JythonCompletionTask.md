# org.das2.jythoncompletion.JythonCompletionTaskCompletions for Jython code.  The completion task is created with the
 editor configured for completions (code and caret position within code),
 and "query" is called which will fill a CompletionResultSet.
JythonCompletionTask( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/text/JTextComponent.html">javax.swing.text.JTextComponent</a> t )
create the completion task on the text component, using its content and caret position.

***
<a name="CLIENT_PROPERTY_INTERPRETER_PROVIDER"></a>
# CLIENT_PROPERTY_INTERPRETER_PROVIDER



***
<a name="cancel"></a>
# cancel
cancel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cancel&unscoped_q=cancel">[search for examples]</a>

***
<a name="doQuery"></a>
# doQuery
doQuery( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a> cc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionResultSet.html">org.das2.jythoncompletion.support.CompletionResultSet</a> resultSet ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

perform the completions query.  This is the heart of Jython completions.

### Parameters:
cc - a CompletionContext
<br>resultSet - a CompletionResultSet

### Returns:
the count

<a href="https://github.com/autoplot/dev/search?q=doQuery&unscoped_q=doQuery">[search for examples]</a>

***
<a name="escapeHtml"></a>
# escapeHtml
escapeHtml( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
s - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=escapeHtml&unscoped_q=escapeHtml">[search for examples]</a>

***
<a name="getIconFor"></a>
# getIconFor
getIconFor( Object jm ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a>

return an identifying icon for the object, or null.

### Parameters:
jm - java.lang.reflect.Method, or PyInteger, etc.

### Returns:
the icon or null.

<a href="https://github.com/autoplot/dev/search?q=getIconFor&unscoped_q=getIconFor">[search for examples]</a>

***
<a name="getImportableCompletions"></a>
# getImportableCompletions
getImportableCompletions( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> source, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a> cc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionResultSet.html">org.das2.jythoncompletion.support.CompletionResultSet</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

get completions by looking at importLookup.jy, which is a list of commonly imported codes.

### Parameters:
source - the script source.
<br>cc - a CompletionContext
<br>result - a CompletionResultSet

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getImportableCompletions&unscoped_q=getImportableCompletions">[search for examples]</a>

***
<a name="getLastLine"></a>
# getLastLine
getLastLine( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
script - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getLastLine&unscoped_q=getLastLine">[search for examples]</a>

***
<a name="getLocalsCompletions"></a>
# getLocalsCompletions
getLocalsCompletions( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a> cc, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionResultSet.html">org.das2.jythoncompletion.support.CompletionResultSet</a> rs ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
interp - a PythonInterpreter
<br>cc - a CompletionContext
<br>rs - a CompletionResultSet

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getLocalsCompletions&unscoped_q=getLocalsCompletions">[search for examples]</a>

getLocalsCompletions( <a href="https://docs.oracle.com/javase/9/docs/api/PythonInterpreter.html">PythonInterpreter</a> interp, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/CompletionContext.html">org.das2.jythoncompletion.CompletionContext</a> cc ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="keySort"></a>
# keySort
keySort( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> lists ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

sorts all the lists by the first list.  
 See http://stackoverflow.com/questions/15400514/syncronized-sorting-between-two-arraylists/24688828#24688828
 Note the key list must be repeated for it to be sorted as well!

### Parameters:
key - the list used to sort
<br>lists - the lists to be sorted, often containing the key as well.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=keySort&unscoped_q=keySort">[search for examples]</a>

***
<a name="query"></a>
# query
query( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionResultSet.html">org.das2.jythoncompletion.support.CompletionResultSet</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
arg0 - a CompletionResultSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=query&unscoped_q=query">[search for examples]</a>

***
<a name="refresh"></a>
# refresh
refresh( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/support/CompletionResultSet.html">org.das2.jythoncompletion.support.CompletionResultSet</a> arg0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
arg0 - a CompletionResultSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=refresh&unscoped_q=refresh">[search for examples]</a>

***
<a name="trimLinesToMakeValid"></a>
# trimLinesToMakeValid
trimLinesToMakeValid( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> script ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

introduced to see if we can pop a little code from the end, in case we
 are within a triple-quoted string.

### Parameters:
script - the script

### Returns:
the script, possibly with a few fewer lines.
### See Also:
<a href='SimplifyScriptSupport.md#alligatorParse'>SimplifyScriptSupport#alligatorParse(java.lang.String)</a> <br>

<a href="https://github.com/autoplot/dev/search?q=trimLinesToMakeValid&unscoped_q=trimLinesToMakeValid">[search for examples]</a>

