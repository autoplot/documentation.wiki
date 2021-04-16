# org.autoplot.bookmarks.BookmarkInternal representation of a Bookmark, containing an Autoplot URI, title, and additional documentation 
 for the URI.  This can also be a folder that contains a list of Bookmarks, or a remote folder that is controlled be
 a remote bookmarks file./
***
<a name="TITLE_ERROR_OCCURRED"></a>
# TITLE_ERROR_OCCURRED



***
<a name="MSG_NO_REMOTE"></a>
# MSG_NO_REMOTE



***
<a name="TOOLTIP_NO_REMOTE"></a>
# TOOLTIP_NO_REMOTE



***
<a name="MSG_REMOTE"></a>
# MSG_REMOTE



***
<a name="TOOLTIP_REMOTE"></a>
# TOOLTIP_REMOTE



***
<a name="MSG_NOT_LOADED"></a>
# MSG_NOT_LOADED



***
<a name="TOOLTIP_NOT_LOADED"></a>
# TOOLTIP_NOT_LOADED



***
<a name="REMOTE_BOOKMARK_DEPTH_LIMIT"></a>
# REMOTE_BOOKMARK_DEPTH_LIMIT

limit on the number of remote containing remote containing remote...

***
<a name="PROP_ICON"></a>
# PROP_ICON



***
<a name="PROP_PARENT"></a>
# PROP_PARENT



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Adds a PropertyChangeListener to the listener list.

### Parameters:
l - The listener to add.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="copy"></a>
# copy
copy(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>



### Returns:
org.autoplot.bookmarks.Bookmark


<a href="https://github.com/autoplot/dev/search?q=copy&unscoped_q=copy">[search for examples]</a>

***
<a name="formatBookmark"></a>
# formatBookmark
formatBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Document.html">org.w3c.dom.Document</a> doc, <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> parent, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a> bookmark ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
doc - a Document
<br>parent - a Element
<br>bookmark - a Bookmark

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=formatBookmark&unscoped_q=formatBookmark">[search for examples]</a>

formatBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a> bookmark ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="formatBooks"></a>
# formatBooks
formatBooks( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> bookmarks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

format the bookmarks into xml for persistent storage.

### Parameters:
bookmarks - List of Bookmark.List or Bookmark

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=formatBooks&unscoped_q=formatBooks">[search for examples]</a>

formatBooks( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> bookmarks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="formatBooksOld"></a>
# formatBooksOld
formatBooksOld( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> bookmarks ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

format the bookmarks into xml for persistent storage.

### Parameters:
bookmarks - List of Bookmark.List or Bookmark

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=formatBooksOld&unscoped_q=formatBooksOld">[search for examples]</a>

***
<a name="getDescription"></a>
# getDescription
getDescription(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getDescription&unscoped_q=getDescription">[search for examples]</a>

***
<a name="getDescriptionUrl"></a>
# getDescriptionUrl
getDescriptionUrl(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

returns the URL, or null if one is not available.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=getDescriptionUrl&unscoped_q=getDescriptionUrl">[search for examples]</a>

***
<a name="getIcon"></a>
# getIcon
getIcon(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a>



### Returns:
javax.swing.ImageIcon


<a href="https://github.com/autoplot/dev/search?q=getIcon&unscoped_q=getIcon">[search for examples]</a>

***
<a name="getId"></a>
# getId
getId(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getId&unscoped_q=getId">[search for examples]</a>

***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark/Folder.html">org.autoplot.bookmarks.Bookmark.Folder</a>



### Returns:
org.autoplot.bookmarks.Bookmark.Folder


<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getTitle"></a>
# getTitle
getTitle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getTitle&unscoped_q=getTitle">[search for examples]</a>

***
<a name="isHidden"></a>
# isHidden
isHidden(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isHidden&unscoped_q=isHidden">[search for examples]</a>

***
<a name="parseBookmark"></a>
# parseBookmark
parseBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>



### Parameters:
data - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a>


<a href="https://github.com/autoplot/dev/search?q=parseBookmark&unscoped_q=parseBookmark">[search for examples]</a>

parseBookmark( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Node.html">org.w3c.dom.Node</a> element, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> vers, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> remoteLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark.html">org.autoplot.bookmarks.Bookmark</a><br>
***
<a name="parseBookmarks"></a>
# parseBookmarks
parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
data - a String

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=parseBookmarks&unscoped_q=parseBookmarks">[search for examples]</a>

parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> data, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> depth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> url ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> remoteLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
parseBookmarks( <a href="https://docs.oracle.com/javase/9/docs/api/org/w3c/dom/Element.html">org.w3c.dom.Element</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> vers, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> remoteLevel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a><br>
***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes a PropertyChangeListener from the listener list.

### Parameters:
l - The listener to remove.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="setDescription"></a>
# setDescription
setDescription( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> description ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
description - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDescription&unscoped_q=setDescription">[search for examples]</a>

***
<a name="setDescriptionUrl"></a>
# setDescriptionUrl
setDescriptionUrl( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a> descriptionUrl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
descriptionUrl - a URL

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDescriptionUrl&unscoped_q=setDescriptionUrl">[search for examples]</a>

***
<a name="setHidden"></a>
# setHidden
setHidden( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> hidden ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
hidden - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setHidden&unscoped_q=setHidden">[search for examples]</a>

***
<a name="setIcon"></a>
# setIcon
setIcon( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/ImageIcon.html">javax.swing.ImageIcon</a> icon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
icon - a ImageIcon

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setIcon&unscoped_q=setIcon">[search for examples]</a>

***
<a name="setId"></a>
# setId
setId( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
id - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setId&unscoped_q=setId">[search for examples]</a>

***
<a name="setParent"></a>
# setParent
setParent( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/bookmarks/Bookmark/Folder.html">org.autoplot.bookmarks.Bookmark.Folder</a> parent ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
parent - a Bookmark.Folder

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParent&unscoped_q=setParent">[search for examples]</a>

***
<a name="setTitle"></a>
# setTitle
setTitle( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> title ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
title - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTitle&unscoped_q=setTitle">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

