# org.autoplot.pngwalk.WalkImageSequence<p>This class maintains a list of <code>WalkImage</code>s and provides functionality
 for navigating through it.  Whenever the current index is changed, whether explicitly
 set or via one of the navigation functions, a <code>PropertyChangeEvent</code> is fired.
 This allows UI code to control the index and view code to respond.</p>

 <p>Access is also provided to the {@link WalkImage} objects so that view
 code can retrieve images, thumbnails, etc.</p>
WalkImageSequence( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> template )
Create an image sequence based on a URI template.

***
<a name="PROP_INDEX"></a>
# PROP_INDEX



***
<a name="PROP_SELECTED_INDECES"></a>
# PROP_SELECTED_INDECES



***
<a name="PROP_IMAGE_LOADED"></a>
# PROP_IMAGE_LOADED



***
<a name="PROP_THUMB_LOADED"></a>
# PROP_THUMB_LOADED



***
<a name="PROP_USESUBRANGE"></a>
# PROP_USESUBRANGE



***
<a name="PROP_SEQUENCE_CHANGED"></a>
# PROP_SEQUENCE_CHANGED



***
<a name="PROP_BADGE_CHANGE"></a>
# PROP_BADGE_CHANGE



***
<a name="PROP_TIMERANGE"></a>
# PROP_TIMERANGE



***
<a name="PROP_STATUS"></a>
# PROP_STATUS



***
<a name="addPropertyChangeListener"></a>
# addPropertyChangeListener
addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

things we fire events for:
   PROP_BADGE_CHANGE
   and others

### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPropertyChangeListener&unscoped_q=addPropertyChangeListener">[search for examples]</a>

addPropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="currentImage"></a>
# currentImage
currentImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>



### Returns:
org.autoplot.pngwalk.WalkImage


<a href="https://github.com/autoplot/dev/search?q=currentImage&unscoped_q=currentImage">[search for examples]</a>

***
<a name="findIndex"></a>
# findIndex
findIndex( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

returns the index of the name, or -1 if the name is not found.  This is not the full 
 filename, but instead just the part of the name within the walk.  For example,
 For example if getTemplate is file:/tmp/$Y$m$d.gif, then the setSelectedName might be 20141111.gif.

### Parameters:
name - the file name.

### Returns:
the index, or -1 if the name is not found.

<a href="https://github.com/autoplot/dev/search?q=findIndex&unscoped_q=findIndex">[search for examples]</a>

***
<a name="first"></a>
# first
first(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Move the index to the first image in the list.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=first&unscoped_q=first">[search for examples]</a>

***
<a name="getActiveSubrange"></a>
# getActiveSubrange
getActiveSubrange(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

return the active subrange of the sequence.  This is the portion of the pngwalk being used.

### Returns:
the subrange of the sequence.
### See Also:
<a href='https://sourceforge.net/p/autoplot/feature-requests/493/'>https://sourceforge.net/p/autoplot/feature-requests/493/</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getActiveSubrange&unscoped_q=getActiveSubrange">[search for examples]</a>

***
<a name="getAllTimes"></a>
# getAllTimes
getAllTimes(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

Return a <code>java.awt.List</code> of the times associated with this sequence.
 This list will include times associated with missing images, and is not restricted
 to any currently active subrange.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>


<a href="https://github.com/autoplot/dev/search?q=getAllTimes&unscoped_q=getAllTimes">[search for examples]</a>

***
<a name="getImage"></a>
# getImage
getImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> image ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>

return the WalkImage object for the given URI.

### Parameters:
image - the location

### Returns:
the object modeling this image.

<a href="https://github.com/autoplot/dev/search?q=getImage&unscoped_q=getImage">[search for examples]</a>

***
<a name="getIndex"></a>
# getIndex
getIndex(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Return the current value of the index, where index is that of the displayImages.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=getIndex&unscoped_q=getIndex">[search for examples]</a>

***
<a name="getQCFilter"></a>
# getQCFilter
getQCFilter(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

returns the current QC filter, where "" means no filter, otherwise 
 the characters indicate:
 <ul>
 <li>o okay are shown
 <li>p problem are shown
 <li>i ignore are shown
 </ul>

### Returns:
the filter, for example "" or "op" for okay and problem.

<a href="https://github.com/autoplot/dev/search?q=getQCFilter&unscoped_q=getQCFilter">[search for examples]</a>

***
<a name="getQCFolder"></a>
# getQCFolder
getQCFolder(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>



### Returns:
java.net.URI


<a href="https://github.com/autoplot/dev/search?q=getQCFolder&unscoped_q=getQCFolder">[search for examples]</a>

***
<a name="getQualityControlSequence"></a>
# getQualityControlSequence
getQualityControlSequence(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlSequence.html">org.autoplot.pngwalk.QualityControlSequence</a>

this may be null if even though we are using QualityControl, if the user
 hasn't logged in yet.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/QualityControlSequence.html">org.autoplot.pngwalk.QualityControlSequence</a>


<a href="https://github.com/autoplot/dev/search?q=getQualityControlSequence&unscoped_q=getQualityControlSequence">[search for examples]</a>

***
<a name="getSelectedIndeces"></a>
# getSelectedIndeces
getSelectedIndeces(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getSelectedIndeces&unscoped_q=getSelectedIndeces">[search for examples]</a>

***
<a name="getSelectedName"></a>
# getSelectedName
getSelectedName(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the name of the selected image.  This is not the full 
 filename, but instead just the part of the name within the walk.  For example,
 For example if getTemplate is file:/tmp/$Y$m$d.gif, then the setSelectedName might be 20141111.gif.

### Returns:
the name of the selected image.

<a href="https://github.com/autoplot/dev/search?q=getSelectedName&unscoped_q=getSelectedName">[search for examples]</a>

***
<a name="getStatus"></a>
# getStatus
getStatus(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

get the current status

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getStatus&unscoped_q=getStatus">[search for examples]</a>

***
<a name="getTemplate"></a>
# getTemplate
getTemplate(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the template representing the sequence.

### Returns:
the template

<a href="https://github.com/autoplot/dev/search?q=getTemplate&unscoped_q=getTemplate">[search for examples]</a>

***
<a name="getTimeSpan"></a>
# getTimeSpan
getTimeSpan(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

Return the time range covered by this sequence.  This is the total range
 of available images, not any currently displayed subrange.  Will be null
 if no date template was used to create the sequence.

### Returns:
the time range covered by this sequence.

<a href="https://github.com/autoplot/dev/search?q=getTimeSpan&unscoped_q=getTimeSpan">[search for examples]</a>

***
<a name="getTimerange"></a>
# getTimerange
getTimerange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

constraint for the limit of the time ranges listed.  Note timespan
 is what was found.  This does not appear to be the current image
 timerange.

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>


<a href="https://github.com/autoplot/dev/search?q=getTimerange&unscoped_q=getTimerange">[search for examples]</a>

***
<a name="imageAt"></a>
# imageAt
imageAt( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>

return the image of the subrange.

### Parameters:
n - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>


<a href="https://github.com/autoplot/dev/search?q=imageAt&unscoped_q=imageAt">[search for examples]</a>

***
<a name="imageAtNoSubRange"></a>
# imageAtNoSubRange
imageAtNoSubRange( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>

get the image in the sequence, regardless of the subrange.

### Parameters:
n - a int

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/WalkImage.html">org.autoplot.pngwalk.WalkImage</a>


<a href="https://github.com/autoplot/dev/search?q=imageAtNoSubRange&unscoped_q=imageAtNoSubRange">[search for examples]</a>

***
<a name="initialLoad"></a>
# initialLoad
initialLoad(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

do the initial listing of the remote filesystem.  This should not
 be done on the event thread, and should be done before the
 sequence is used.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=initialLoad&unscoped_q=initialLoad">[search for examples]</a>

***
<a name="isShowMissing"></a>
# isShowMissing
isShowMissing(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isShowMissing&unscoped_q=isShowMissing">[search for examples]</a>

***
<a name="isUseSubRange"></a>
# isUseSubRange
isUseSubRange(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isUseSubRange&unscoped_q=isUseSubRange">[search for examples]</a>

***
<a name="last"></a>
# last
last(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Move the image to the last image in the list.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=last&unscoped_q=last">[search for examples]</a>

***
<a name="next"></a>
# next
next(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Advance the index to the next image in the list.  If the index is already
 at the last image, do nothing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=next&unscoped_q=next">[search for examples]</a>

***
<a name="prev"></a>
# prev
prev(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Step the index to the previous image in the list.  If the index is already
 at the first image, do nothing.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=prev&unscoped_q=prev">[search for examples]</a>

***
<a name="propertyChange"></a>
# propertyChange
propertyChange( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeEvent.html">java.beans.PropertyChangeEvent</a> e ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
e - a PropertyChangeEvent

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=propertyChange&unscoped_q=propertyChange">[search for examples]</a>

***
<a name="removePropertyChangeListener"></a>
# removePropertyChangeListener
removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> l ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
l - a PropertyChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePropertyChangeListener&unscoped_q=removePropertyChangeListener">[search for examples]</a>

removePropertyChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> propertyName, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/PropertyChangeListener.html">java.beans.PropertyChangeListener</a> listener ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setActiveSubrange"></a>
# setActiveSubrange
setActiveSubrange( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> first, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> last ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the sequence's active subrange to a range from first to last, inclusive.
 First and last are indices into the list obtained from <code>getAllTimes()</code>.

### Parameters:
first - a int
<br>last - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setActiveSubrange&unscoped_q=setActiveSubrange">[search for examples]</a>

setActiveSubrange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="setIndex"></a>
# setIndex
setIndex( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set the index explicitly.

### Parameters:
index - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setIndex&unscoped_q=setIndex">[search for examples]</a>

***
<a name="setQCFilter"></a>
# setQCFilter
setQCFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

string containing combination of "opi" meaning that each should be shown.
 "" will show everything.  The list can include:<ul>
 <li>o okay are shown
 <li>p problem are shown
 <li>i ignore are shown
 </ul>

### Parameters:
s - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setQCFilter&unscoped_q=setQCFilter">[search for examples]</a>

***
<a name="setQCFolder"></a>
# setQCFolder
setQCFolder( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> folder ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
folder - a URI

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setQCFolder&unscoped_q=setQCFolder">[search for examples]</a>

***
<a name="setSelectedIndeces"></a>
# setSelectedIndeces
setSelectedIndeces( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> sel ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
sel - a java.util.List

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setSelectedIndeces&unscoped_q=setSelectedIndeces">[search for examples]</a>

***
<a name="setShowMissing"></a>
# setShowMissing
setShowMissing( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> showMissing ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
showMissing - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setShowMissing&unscoped_q=setShowMissing">[search for examples]</a>

***
<a name="setTimerange"></a>
# setTimerange
setTimerange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timerange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

constraint for the limit of the time ranges listed.  Note timespan
 is what was found.

### Parameters:
timerange - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTimerange&unscoped_q=setTimerange">[search for examples]</a>

***
<a name="setUseSubRange"></a>
# setUseSubRange
setUseSubRange( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> useSubRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
useSubRange - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setUseSubRange&unscoped_q=setUseSubRange">[search for examples]</a>

***
<a name="size"></a>
# size
size(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the number of images in the sequence.

### Returns:
the number of images in the sequence.

<a href="https://github.com/autoplot/dev/search?q=size&unscoped_q=size">[search for examples]</a>

***
<a name="skipBy"></a>
# skipBy
skipBy( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Skip forward or backward by the specified number of images.  Positive
 numbers skip forward; negative skip backward.  If skipping the requested
 number of frames would put the index out of range, the skip moves to the
 last or first image, as appropriate.

### Parameters:
n - The number of images to skip.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=skipBy&unscoped_q=skipBy">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

