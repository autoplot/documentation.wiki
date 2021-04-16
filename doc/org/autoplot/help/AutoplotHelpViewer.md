# org.autoplot.help.AutoplotHelpViewer<p>Extends the BasicContentViewerUI to allow the use of external links in
 the JavaHelp html.  Any link with an explicitly specified protocol of <code>http</code>,
 <code>ftp</code>, or <code>mailto</code> will be opened in the desktop
 default application.</p>

 <p>This class never need be instantiated directly; the JavaHelp system is told
 to use it as the viewer.</p>
AutoplotHelpViewer( <a href="https://docs.oracle.com/javase/9/docs/api/JHelpContentViewer.html">JHelpContentViewer</a> x )


***
<a name="createUI"></a>
# createUI
createUI( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/plaf/ComponentUI.html">javax.swing.plaf.ComponentUI</a>



### Parameters:
x - a JComponent

### Returns:
javax.swing.plaf.ComponentUI


<a href="https://github.com/autoplot/dev/search?q=createUI&unscoped_q=createUI">[search for examples]</a>

***
<a name="hyperlinkUpdate"></a>
# hyperlinkUpdate
hyperlinkUpdate( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/HyperlinkEvent.html">javax.swing.event.HyperlinkEvent</a> he ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
he - a HyperlinkEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=hyperlinkUpdate&unscoped_q=hyperlinkUpdate">[search for examples]</a>

