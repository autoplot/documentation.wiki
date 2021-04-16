# org.das2.qds.filters.FilterEditorPanelInterface for adding small GUIs to control each of the filters.  For example
 "|divide(5)" is controlled with a GUI that accepts the float parameter that 
 might check that the operand is not zero.  These should each implement get
 and setFilter, and fire off a property change event when the value is changed,
 so the GUI can be interactively.
***
<a name="PROP_FILTER"></a>
# PROP_FILTER



***
<a name="getFilter"></a>
# getFilter
getFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the filter specified by the GUI.  The filter string will
 start with the pipe character.  This may be called from off of the event
 thread!

### Returns:
the filter string

<a href="https://github.com/autoplot/dev/search?q=getFilter&unscoped_q=getFilter">[search for examples]</a>

***
<a name="getPanel"></a>
# getPanel
getPanel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JPanel.html">javax.swing.JPanel</a>

the panel for this editor.

### Returns:
the panel for this editor.

<a href="https://github.com/autoplot/dev/search?q=getPanel&unscoped_q=getPanel">[search for examples]</a>

***
<a name="setExpertMode"></a>
# setExpertMode
setExpertMode( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> expert ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

If false, then remove options which might break products.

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

configure the GUI based on this input

### Parameters:
ds - the data that will be input to the filter

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setInput&unscoped_q=setInput">[search for examples]</a>

***
<a name="validateFilter"></a>
# validateFilter
validateFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filter, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the filter is valid

### Parameters:
filter - "slice1(-1)"
<br>in - the input, or null.

### Returns:
false if the input is clearly not valid.

<a href="https://github.com/autoplot/dev/search?q=validateFilter&unscoped_q=validateFilter">[search for examples]</a>

