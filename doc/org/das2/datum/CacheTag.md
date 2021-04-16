# org.das2.datum.CacheTagCacheTags are used to represent the coverage of datasets stored in a cache, and are
 the reference used to decide if a cache entry is capable of satisfying a data request.
CacheTag( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> resolution )
Constructs a new CacheTag.

CacheTag( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> resolution )
Constructs a new CacheTag.

***
<a name="INTRINSIC"></a>
# INTRINSIC



***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> tag1, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> tag2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a>

Appends two CacheTags, when possible.  The new range covers the ranges, and the resolution is the lower of the two.

### Parameters:
tag1 - a CacheTag
<br>tag2 - a CacheTag that is adjacent to tag1

### Returns:
a CacheTag that covers both CacheTags precisely.

<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

***
<a name="contains"></a>
# contains
contains( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> tag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Indicates if the cache tag the the capability of satifying the given cache tag.  If the tag has a lower (courser) resolution and its bounds are within
 this CacheTag.

### Parameters:
tag - a CacheTag to test.

### Returns:
true if the tag has a lower resolution and its bounds are within
 this CacheTag.

<a href="https://github.com/autoplot/dev/search?q=contains&unscoped_q=contains">[search for examples]</a>

***
<a name="getRange"></a>
# getRange
getRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

the range covered by the cache tag.

### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=getRange&unscoped_q=getRange">[search for examples]</a>

***
<a name="getResolution"></a>
# getResolution
getResolution(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

the resolution of the cache tag, which may be null.

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getResolution&unscoped_q=getResolution">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Returns a string representation of the object.

### Returns:
a human consumable representation of the cache tag.  This should fit on
 one line as it is used to list cache contents.

<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

