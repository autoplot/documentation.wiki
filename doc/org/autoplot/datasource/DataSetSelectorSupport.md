# org.autoplot.datasource.DataSetSelectorSupportAdditional actions for the DataSetSelector.
***
<a name="browseLocal"></a>
# browseLocal
browseLocal( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Show a file chooser component, and return the name of a data or .vap file.

### Parameters:
parent - parent component for focus.

### Returns:
the URI for the vap file.

<a href="https://github.com/autoplot/dev/search?q=browseLocal&unscoped_q=browseLocal">[search for examples]</a>

***
<a name="browseLocalVap"></a>
# browseLocalVap
browseLocalVap( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Component.html">java.awt.Component</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> initialSelection ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Show a file chooser component, and return the name of a .vap file.

### Parameters:
parent - parent component for focus.  If a dataSetSelector is
 used then its timerange is used for the initial timerange.
 This will now allow a non-local vap to be browsed as well.
<br>initialSelection - if non-null, then the initial selection.

### Returns:
the URI for the vap file, or null if cancel was pressed.

<a href="https://github.com/autoplot/dev/search?q=browseLocalVap&unscoped_q=browseLocalVap">[search for examples]</a>

***
<a name="getPluginsText"></a>
# getPluginsText
getPluginsText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getPluginsText&unscoped_q=getPluginsText">[search for examples]</a>

***
<a name="openLocalAction"></a>
# openLocalAction
openLocalAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>

get "Add Plot from Local File..." action

### Returns:
the action

<a href="https://github.com/autoplot/dev/search?q=openLocalAction&unscoped_q=openLocalAction">[search for examples]</a>

***
<a name="openLocalVapAction"></a>
# openLocalVapAction
openLocalVapAction(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/Action.html">javax.swing.Action</a>

get the "Open .vap File..." action

### Returns:
the action

<a href="https://github.com/autoplot/dev/search?q=openLocalVapAction&unscoped_q=openLocalVapAction">[search for examples]</a>

