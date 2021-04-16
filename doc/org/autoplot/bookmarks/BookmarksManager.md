# org.autoplot.bookmarks.BookmarksManagerObject for managing the user's bookmarks.  This object sits quietly beside the Autoplot
 UI, becoming visible when the user asks to manage bookmarks.  This also populates the Bookmarks
 submenu.
BookmarksManager( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> modal )
creates new BookmarksManager.  Use

BookmarksManager( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Frame.html">java.awt.Frame</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> modal, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name )
Creates new BookmarksManager

***
<a name="addBookmark"></a>
# addBookmark
addBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>



### Parameters:
surl - a String

### Returns:
org.autoplot.bookmarks.Bookmark


<a href="https://github.com/autoplot/dev/search?q=addBookmark&unscoped_q=addBookmark">[search for examples]</a>

***
<a name="findBookmarkByUri"></a>
# findBookmarkByUri
findBookmarkByUri( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> list, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> bookmarkURI, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> remoteLimit ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>

return the first bookmark with the URI that matches the bookmarkURI.  This is introduced
 to allow the tools bookmarks to be a set of trusted bookmarks.  
 
 See https://sourceforge.net/p/autoplot/bugs/1270/

### Parameters:
list - bookmarks list, such as manager.getList();
<br>bookmarkURI - the URI to find.
<br>remoteLimit - the number of times we can look at remote files.

### Returns:
null if the bookmark is not found.

<a href="https://github.com/autoplot/dev/search?q=findBookmarkByUri&unscoped_q=findBookmarkByUri">[search for examples]</a>

***
<a name="getModel"></a>
# getModel
getModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/BookmarksManagerModel.html">org.autoplot.bookmarks.BookmarksManagerModel</a>



### Returns:
org.autoplot.bookmarks.BookmarksManagerModel


<a href="https://github.com/autoplot/dev/search?q=getModel&unscoped_q=getModel">[search for examples]</a>

***
<a name="getSelectedBookmark"></a>
# getSelectedBookmark
getSelectedBookmark(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>

provide a means to get the selection.

### Returns:
the selected bookmark

<a href="https://github.com/autoplot/dev/search?q=getSelectedBookmark&unscoped_q=getSelectedBookmark">[search for examples]</a>

***
<a name="hasPrefNode"></a>
# hasPrefNode
hasPrefNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> nodeName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the preference node exists.

### Parameters:
nodeName - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>


<a href="https://github.com/autoplot/dev/search?q=hasPrefNode&unscoped_q=hasPrefNode">[search for examples]</a>

***
<a name="haveRemoteBookmark"></a>
# haveRemoteBookmark
haveRemoteBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> bookmarksFile ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if we are already using the remote bookmark, marked as a remote bookmark,
 at the root level.

### Parameters:
bookmarksFile - a String

### Returns:
true if we already have the bookmark.

<a href="https://github.com/autoplot/dev/search?q=haveRemoteBookmark&unscoped_q=haveRemoteBookmark">[search for examples]</a>

***
<a name="isEdit"></a>
# isEdit
isEdit(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isEdit&unscoped_q=isEdit">[search for examples]</a>

***
<a name="isPlay"></a>
# isPlay
isPlay(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isPlay&unscoped_q=isPlay">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="printBooks"></a>
# printBooks
printBooks( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> book, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> indent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
book - a java.util.List
<br>indent - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=printBooks&unscoped_q=printBooks">[search for examples]</a>

printBooks( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a> book, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> indent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="reload"></a>
# reload
reload(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reload the bookmarks from disk.  Remote bookmarks will be reloaded slightly later.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reload&unscoped_q=reload">[search for examples]</a>

***
<a name="resetPrefNode"></a>
# resetPrefNode
resetPrefNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> nodeName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

rename the pref node, to aid with version changes.  E.g. convert autoplot.xml to bookmarks.xml

### Parameters:
nodeName - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetPrefNode&unscoped_q=resetPrefNode">[search for examples]</a>

***
<a name="resetToDefault"></a>
# resetToDefault
resetToDefault( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
surl - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=resetToDefault&unscoped_q=resetToDefault">[search for examples]</a>

***
<a name="setAddBookmark"></a>
# setAddBookmark
setAddBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a Bookmark

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setAddBookmark&unscoped_q=setAddBookmark">[search for examples]</a>

***
<a name="setHidePlotButtons"></a>
# setHidePlotButtons
setHidePlotButtons( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> b ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
b - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHidePlotButtons&unscoped_q=setHidePlotButtons">[search for examples]</a>

***
<a name="setPlotActionsVisible"></a>
# setPlotActionsVisible
setPlotActionsVisible( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Hide the plot and edit buttons, because sometimes they are confusing.  For example
 we click "add bookmark" because we have a plot we want to keep.  It wouldn't 
 make sense for this editor to offer plot as an action because we have it
 plotted already.

### Parameters:
v - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPlotActionsVisible&unscoped_q=setPlotActionsVisible">[search for examples]</a>

***
<a name="setPrefNode"></a>
# setPrefNode
setPrefNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> nodeName, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propName, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> deft ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

setting this makes this manager the authority on bookmarks.  For example, 
<blockquote><pre><small>
 man.setPrefNode( "bookmarks", "autoplot.default.bookmarks",  "http://autoplot.org/data/bookmarks.xml" );
</small></pre></blockquote>

### Parameters:
nodeName - the name for the set of bookmarks.
<br>propName - property containing the URL for the default bookmarks
<br>deft - value to use if the propName has not been set.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setPrefNode&unscoped_q=setPrefNode">[search for examples]</a>

setPrefNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> nodeName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="updateBookmarks"></a>
# updateBookmarks
updateBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a> bookmarksMenu, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a> dataSetSelector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the bookmarks to the JMenu.

### Parameters:
bookmarksMenu - a JMenu
<br>dataSetSelector - a DataSetSelector

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=updateBookmarks&unscoped_q=updateBookmarks">[search for examples]</a>

updateBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a> bookmarksMenu, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a> dataSetSelector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
updateBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JMenu.html">javax.swing.JMenu</a> bookmarksMenu, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> afterName, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/AutoplotUI.html">org.autoplot.AutoplotUI</a> app, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSetSelector.html">org.autoplot.datasource.DataSetSelector</a> dataSetSelector ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
