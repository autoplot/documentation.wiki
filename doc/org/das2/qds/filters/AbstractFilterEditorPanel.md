# org.das2.qds.filters.AbstractFilterEditorPanelImplements the typical filter, where we don't care about the input data and
 the filter itself implements the GUI.  Note when the filter property would change, 
 the implementation must fire off a property change.
AbstractFilterEditorPanel( )


***
<a name="getFilter"></a>
# getFilter
getFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the filter specified by the GUI.  The filter string will
 start with the pipe character.  When this would change, implementations should fire
 off a property change event like so:
<blockquote><pre>
firePropertyChange( PROP_FILTER, null, ff );
</pre></blockquote>
 where ff is the new value.

### Returns:
the filter string

<a href="https://github.com/autoplot/dev/search?q=getFilter&unscoped_q=getFilter">[search for examples]</a>

***
<a name="getPanel"></a>
# getPanel
getPanel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a>



### Returns:
javax.swing.JPanel


<a href="https://github.com/autoplot/dev/search?q=getPanel&unscoped_q=getPanel">[search for examples]</a>

***
<a name="setExpertMode"></a>
# setExpertMode
setExpertMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> expert ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
expert - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setExpertMode&unscoped_q=setExpertMode">[search for examples]</a>

***
<a name="setFilter"></a>
# setFilter
setFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filter ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

configure the GUI based on this filter.  The filter string will
 start with the pipe character.

### Parameters:
filter - the filter string

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFilter&unscoped_q=setFilter">[search for examples]</a>

***
<a name="setInput"></a>
# setInput
setInput( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setInput&unscoped_q=setInput">[search for examples]</a>

***
<a name="validateFilter"></a>
# validateFilter
validateFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filter, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
filter - a String
<br>in - a QDataSet

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=validateFilter&unscoped_q=validateFilter">[search for examples]</a>

