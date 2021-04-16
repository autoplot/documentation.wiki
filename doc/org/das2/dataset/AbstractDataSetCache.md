# org.das2.dataset.AbstractDataSetCacheKeeps keep track of cache statistics and to give consistent
 log messages, and provides the Entry class.
AbstractDataSetCache( )


***
<a name="hits"></a>
# hits



***
<a name="misses"></a>
# misses



***
<a name="coalese"></a>
# coalese
coalese( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a> result ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>

return the DataSet described by the set of DataSets if possible.

### Parameters:
result - a java.util.List

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=coalese&unscoped_q=coalese">[search for examples]</a>

***
<a name="haveStored"></a>
# haveStored
haveStored( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> cacheTag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
dsd - a DataSetDescriptor
<br>cacheTag - a CacheTag

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=haveStored&unscoped_q=haveStored">[search for examples]</a>

***
<a name="isResetCache"></a>
# isResetCache
isResetCache(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Getter for property resetCache.

### Returns:
Value of property resetCache.

<a href="https://github.com/autoplot/dev/search?q=isResetCache&unscoped_q=isResetCache">[search for examples]</a>

***
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

reset the internal state of the cache

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=reset&unscoped_q=reset">[search for examples]</a>

***
<a name="retrieve"></a>
# retrieve
retrieve( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> cacheTag ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
dsd - a DataSetDescriptor
<br>cacheTag - a CacheTag

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=retrieve&unscoped_q=retrieve">[search for examples]</a>

***
<a name="setResetCache"></a>
# setResetCache
setResetCache( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> resetCache ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property resetCache.

### Parameters:
resetCache - New value of property resetCache.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setResetCache&unscoped_q=setResetCache">[search for examples]</a>

***
<a name="store"></a>
# store
store( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSetDescriptor.html">org.das2.dataset.DataSetDescriptor</a> dsd, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a> cacheTag, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> data ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
dsd - a DataSetDescriptor
<br>cacheTag - a CacheTag
<br>data - a DataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=store&unscoped_q=store">[search for examples]</a>

