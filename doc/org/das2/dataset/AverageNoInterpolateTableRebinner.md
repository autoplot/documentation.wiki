# org.das2.dataset.AverageNoInterpolateTableRebinnerThis rebinner will bin average elements that fall on the same bin, and will enlarge cells that
 cover multiple bins.  This is done efficiently, and also does not introduce half-pixel aliasing because
 input cells covering multiple output cells are averaged weighting by overlap.
AverageNoInterpolateTableRebinner( )


***
<a name="isNearestNeighbor"></a>
# isNearestNeighbor
isNearestNeighbor(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isNearestNeighbor&unscoped_q=isNearestNeighbor">[search for examples]</a>

***
<a name="rebin"></a>
# rebin
rebin( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a> ds, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddx, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/RebinDescriptor.html">org.das2.dataset.RebinDescriptor</a> ddy ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/dataset/DataSet.html">org.das2.dataset.DataSet</a>



### Parameters:
ds - a DataSet
<br>ddx - a RebinDescriptor
<br>ddy - a RebinDescriptor

### Returns:
org.das2.dataset.DataSet


<a href="https://github.com/autoplot/dev/search?q=rebin&unscoped_q=rebin">[search for examples]</a>

***
<a name="setNearestNeighbor"></a>
# setNearestNeighbor
setNearestNeighbor( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> v ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
v - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setNearestNeighbor&unscoped_q=setNearestNeighbor">[search for examples]</a>

