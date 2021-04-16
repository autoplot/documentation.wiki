# org.autoplot.datasource.RecentComboBoxModelProvide a comboBoxModel so that the ComboBox remembers recent entries.  This listens for ActionEvents from a
 JComboBox and adds valid items to its droplist.  The recent entries are stored in the bookmarks folder in the
 file "recent.PREF.txt" where PREF is a string assigned to this object identifying the theme, such as
 "timerange".  Specifically, the event is validated and recorded into the file, then the file is loaded,
 sorted and saved again.
RecentComboBoxModel( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pref )


***
<a name="actionPerformed"></a>
# actionPerformed
actionPerformed( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/event/ActionEvent.html">java.awt.event.ActionEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a ActionEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=actionPerformed&unscoped_q=actionPerformed">[search for examples]</a>

***
<a name="setVerifier"></a>
# setVerifier
setVerifier( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/RecentComboBoxModel/InputVerifier.html">org.autoplot.datasource.RecentComboBoxModel.InputVerifier</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

allow filtering of invalid entries so they aren't recorded in history.

### Parameters:
v - a RecentComboBoxModel.InputVerifier

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setVerifier&unscoped_q=setVerifier">[search for examples]</a>

