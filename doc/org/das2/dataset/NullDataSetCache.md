# org.das2.dataset.NullDataSetCacheDataSetCache that does no caching at all.  This is useful for batch
 mode or when dataset caching is undesirable.
NullDataSetCache( )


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
<a name="reset"></a>
# reset
reset(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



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

