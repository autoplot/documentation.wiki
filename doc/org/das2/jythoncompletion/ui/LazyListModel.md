# org.das2.jythoncompletion.ui.LazyListModelModel that can compute its values lazily and moreover handle some
 kind of filtering.

 Made public just to test an impl of Children.EntrySource based on this
 filtering list.
***
<a name="addListDataListener"></a>
# addListDataListener
addListDataListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListDataListener.html">javax.swing.event.ListDataListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a ListDataListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addListDataListener&unscoped_q=addListDataListener">[search for examples]</a>

***
<a name="contentsChanged"></a>
# contentsChanged
contentsChanged( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListDataEvent.html">javax.swing.event.ListDataEvent</a> listDataEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listDataEvent - a ListDataEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=contentsChanged&unscoped_q=contentsChanged">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ListModel.html">javax.swing.ListModel</a> listModel, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/ui/LazyListModel/Filter.html">org.das2.jythoncompletion.ui.LazyListModel.Filter</a> f, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> expectedRadio, Object defValue ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/jythoncompletion/ui/LazyListModel.html">org.das2.jythoncompletion.ui.LazyListModel</a>

Factory method to create new filtering lazy model.

### Parameters:
listModel - a javax.swing.ListModel
<br>f - a LazyListModel.Filter
<br>expectedRadio - a double
<br>defValue - a Object

### Returns:
org.das2.jythoncompletion.ui.LazyListModel


<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

***
<a name="getElementAt"></a>
# getElementAt
getElementAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; Object

If value is not know for given index and CREATE.get() is Boolean.FALSE it returns defaultValue.

### Parameters:
index - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getElementAt&unscoped_q=getElementAt">[search for examples]</a>

***
<a name="getSize"></a>
# getSize
getSize(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getSize&unscoped_q=getSize">[search for examples]</a>

***
<a name="intervalAdded"></a>
# intervalAdded
intervalAdded( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListDataEvent.html">javax.swing.event.ListDataEvent</a> listDataEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listDataEvent - a ListDataEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=intervalAdded&unscoped_q=intervalAdded">[search for examples]</a>

***
<a name="intervalRemoved"></a>
# intervalRemoved
intervalRemoved( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListDataEvent.html">javax.swing.event.ListDataEvent</a> listDataEvent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listDataEvent - a ListDataEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=intervalRemoved&unscoped_q=intervalRemoved">[search for examples]</a>

***
<a name="removeListDataListener"></a>
# removeListDataListener
removeListDataListener( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/event/ListDataListener.html">javax.swing.event.ListDataListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a ListDataListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeListDataListener&unscoped_q=removeListDataListener">[search for examples]</a>

***
<a name="run"></a>
# run
run(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

When executed, updateYourAssumeptions.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=run&unscoped_q=run">[search for examples]</a>

