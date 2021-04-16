# org.autoplot.RecentUrisDialogPresent GUI showing history of plotted URIs with buttons for
 ok, plotting below, as an overplot, or editing.  The getModifiers()
 method is called to see which action was pressed:
<pre>
   0                    replace plot
   KeyEvent.CTRL_MASK   plot below
   KeyEvent.SHIFT_MASK  overplot
   KeyEvent.ALT_MASK    edit this URI.
 </pre>
RecentUrisDialog( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> modal )
Creates new form RecentUrisDialog

***
<a name="PROP_CANCELLED"></a>
# PROP_CANCELLED



***
<a name="PROP_MODIFIERS"></a>
# PROP_MODIFIERS



***
<a name="getModifiers"></a>
# getModifiers
getModifiers(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getModifiers&unscoped_q=getModifiers">[search for examples]</a>

***
<a name="getSelectedURI"></a>
# getSelectedURI
getSelectedURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getSelectedURI&unscoped_q=getSelectedURI">[search for examples]</a>

***
<a name="isCancelled"></a>
# isCancelled
isCancelled(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isCancelled&unscoped_q=isCancelled">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - the command line arguments

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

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

set the filter constraining the list.

### Parameters:
filter - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFilter&unscoped_q=setFilter">[search for examples]</a>

***
<a name="setModifiers"></a>
# setModifiers
setModifiers( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> modifiers ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
modifiers - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setModifiers&unscoped_q=setModifiers">[search for examples]</a>

