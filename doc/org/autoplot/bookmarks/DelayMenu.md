# org.autoplot.bookmarks.DelayMenuJMenu that delays creating children until the folder is exposed.  Otherwise we would have thousands of
 JMenuItems created at once, which showed to be slow.
***
<a name="calculateMenu"></a>
# calculateMenu
calculateMenu( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a> menu, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> bookmarks, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionListener.html">java.awt.event.ActionListener</a> a ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

calculate a menu from the bookmarks, where when a bookmark is selected, an ActionEvent
 is fired with the actionCommand equal to the URI.  This was introduced to support
 invoking one of a set of scripts.

### Parameters:
menu - a JMenu
<br>bookmarks - a java.util.List
<br>a - a ActionListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=calculateMenu&unscoped_q=calculateMenu">[search for examples]</a>

