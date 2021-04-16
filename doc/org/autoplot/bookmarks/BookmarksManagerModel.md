# org.autoplot.bookmarks.BookmarksManagerModelInternal model for managing a set of bookmarks.
BookmarksManagerModel( )


***
<a name="PROP_LIST"></a>
# PROP_LIST



***
<a name="PROP_BOOKMARK"></a>
# PROP_BOOKMARK

the contents of a bookmark changed, like the title or URL.

***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="addRemoteBookmarks"></a>
# addRemoteBookmarks
addRemoteBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the bookmarks in the remote URL to the list.

### Parameters:
surl - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addRemoteBookmarks&unscoped_q=addRemoteBookmarks">[search for examples]</a>

addRemoteBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a> selectedBookmark ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="getList"></a>
# getList
getList(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

get the bookmarks as a list.  This is a mutable copy of the internal list.

### Returns:
the list of bookmarks.

<a href="https://github.com/autoplot/dev/search?q=getList&unscoped_q=getList">[search for examples]</a>

***
<a name="getTreeModel"></a>
# getTreeModel
getTreeModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/tree/TreeModel.html">javax.swing.tree.TreeModel</a>

get a TreeModel of the internal model, so GUIs can show the state.

### Returns:
a TreeModel.

<a href="https://github.com/autoplot/dev/search?q=getTreeModel&unscoped_q=getTreeModel">[search for examples]</a>

***
<a name="importList"></a>
# importList
importList( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> books ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

merge the given list into the list.

### Parameters:
books - a java.util.List

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=importList&unscoped_q=importList">[search for examples]</a>

***
<a name="mergeList"></a>
# mergeList
mergeList( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> src, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> dest ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

merge in the bookmarks.  Items with the same title are repeated, and
 folders with the same name are merged.  When merging in a remote folder,
 the entire folder is replaced.

### Parameters:
src - the items to merge in
<br>dest - the list to update.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=mergeList&unscoped_q=mergeList">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
propertyName - a String
<br>listener - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setList"></a>
# setList
setList( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> list ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the bookmarks list.  This is used as the internal list, without making a copy.

### Parameters:
list - list of bookmarks.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setList&unscoped_q=setList">[search for examples]</a>

