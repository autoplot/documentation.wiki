# org.das2.qds.BundleDataSetcreate a higher rank dataset with dim 1 being a bundle dimension.  Each
 dataset must have the same length.

 Note this was created before BUNDLE_1 and bundle descriptor datasets were
 introduced, so this code is suspect.  TODO: review and ensure compatibility
 with updates to bundle dataset semantics.

 Copied from JoinDataSet in June 2009
 Modification History:<ul>
 <li> 2012-07-17: allow rank 2 datasets to be bundled.  TODO: really?  code doesn't look like it!
 <li> See https://sourceforge.net/p/autoplot/feature-requests/267/
 </ul>
BundleDataSet( )
Creates a new instance of BundleDataSet that accepts rank 1 datasets.
 (Rank 2 and up are not yet supported.)

BundleDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> rank )
Creates a new instance of BundleDataSet with the given rank.  Rank 1
 datasets can bundle rank 0 datasets, while rank 2 can only bundle
 rank 1 datasets with the same depend_0.

BundleDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds )
create a bundle with the first dataset.  The result will have 
 rank N+1 where ds has rank N.

***
<a name="bundle"></a>
# bundle
bundle( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

add the dataset to the bundle of datasets.  Currently this implementation only supports rank N-1 datasets (N is this
 dataset's rank), but the QDataSet spec allows for qube datasets of any rank&gt;1 to be bundled.  This limitation will be removed
 in a future version.  (Note QDataSet changes http://autoplot.org/QDataSet#2011-Apr-13)

### Parameters:
ds - a QDataSet

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=bundle&unscoped_q=bundle">[search for examples]</a>

***
<a name="createRank0Bundle"></a>
# createRank0Bundle
createRank0Bundle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/BundleDataSet.html">org.das2.qds.BundleDataSet</a>

return a BundleDataSet for bundling rank 0 datasets.  The result
 will be a rank 1 datasets with BUNDLE_0 non-null.

### Returns:
a rank 1 BundleDataSet

<a href="https://github.com/autoplot/dev/search?q=createRank0Bundle&unscoped_q=createRank0Bundle">[search for examples]</a>

***
<a name="createRank1Bundle"></a>
# createRank1Bundle
createRank1Bundle(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/BundleDataSet.html">org.das2.qds.BundleDataSet</a>

return a BundleDataSet for bundling rank 1 datasets.  The result
 will be a rank 2 datasets with BUNDLE_1 non-null.

### Returns:
a rank 2 BundleDataSet

<a href="https://github.com/autoplot/dev/search?q=createRank1Bundle&unscoped_q=createRank1Bundle">[search for examples]</a>

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="property"></a>
# property
property( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; Object



### Parameters:
name - a String
<br>i0 - a int

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=property&unscoped_q=property">[search for examples]</a>

***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

***
<a name="unbundle"></a>
# unbundle
unbundle( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

allow to simply unbundle the dataset.  If the bundle has DEPEND_0, then
 DEPEND_0 may be added to the result.

### Parameters:
i - the index.

### Returns:
the dataset at i.

<a href="https://github.com/autoplot/dev/search?q=unbundle&unscoped_q=unbundle">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i0 - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i3 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
