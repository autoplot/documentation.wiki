# org.autoplot.pngwalk.QualityControlRecord
***
<a name="PROP_STATUS"></a>
# PROP_STATUS



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

***
<a name="getCommentsHTML"></a>
# getCommentsHTML
getCommentsHTML(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getCommentsHTML&unscoped_q=getCommentsHTML">[search for examples]</a>

***
<a name="getImageURI"></a>
# getImageURI
getImageURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>



### Returns:
java.net.URI


<a href="https://github.com/autoplot/dev/search?q=getImageURI&unscoped_q=getImageURI">[search for examples]</a>

***
<a name="getLastComment"></a>
# getLastComment
getLastComment(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the last comment.

### Returns:
the last comment, or "" if no comments have been added.

<a href="https://github.com/autoplot/dev/search?q=getLastComment&unscoped_q=getLastComment">[search for examples]</a>

***
<a name="getNewCommentText"></a>
# getNewCommentText
getNewCommentText(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getNewCommentText&unscoped_q=getNewCommentText">[search for examples]</a>

***
<a name="getRecord"></a>
# getRecord
getRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> imageURI ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlRecord.html">org.autoplot.pngwalk.QualityControlRecord</a>

Retrieve the quality control record for the named pngwalk image.  It is assumed that
 the previously saved record, if there is one, exists in the same folder as the image.  If
 a saved record is not found, a new one will be created.

### Parameters:
imageURI - a URI

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlRecord.html">org.autoplot.pngwalk.QualityControlRecord</a>


<a href="https://github.com/autoplot/dev/search?q=getRecord&unscoped_q=getRecord">[search for examples]</a>

getRecord( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> imageURI, <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> qcFolder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlRecord.html">org.autoplot.pngwalk.QualityControlRecord</a><br>
***
<a name="getStatus"></a>
# getStatus
getStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlRecord/Status.html">org.autoplot.pngwalk.QualityControlRecord.Status</a>



### Returns:
org.autoplot.pngwalk.QualityControlRecord.Status


<a href="https://github.com/autoplot/dev/search?q=getStatus&unscoped_q=getStatus">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

***
<a name="save"></a>
# save
save(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=save&unscoped_q=save">[search for examples]</a>

***
<a name="setNewCommentText"></a>
# setNewCommentText
setNewCommentText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> reviewer, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> commentText ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the "new" commentText on this record.  This commentText will be appended to the existing
 list of comments when the record is written.

### Parameters:
reviewer - a String
<br>commentText - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setNewCommentText&unscoped_q=setNewCommentText">[search for examples]</a>

***
<a name="setStatus"></a>
# setStatus
setStatus( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlRecord/Status.html">org.autoplot.pngwalk.QualityControlRecord.Status</a> newStatus ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
newStatus - a QualityControlRecord.Status

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setStatus&unscoped_q=setStatus">[search for examples]</a>

