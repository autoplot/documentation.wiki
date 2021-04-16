# org.autoplot.aggregator.AggregatingDataSourceData Source that aggregates (or combines) the data from granule files containing 
 data for intervals.  For example, 
 https://cdaweb.gsfc.nasa.gov/istp_public/data/polar/hydra/hyd_h0/$Y/po_h0_hyd_$Y$m$d_v$v.cdf?ELECTRON_DIFFERENTIAL_ENERGY_FLUX&timerange=20000109
 is the aggregation of daily files from the CDAWeb.  This provides an 
 easy method for storing a long time series without having a complex 
 data server.
 
 The result of this is not guaranteed to be monotonically increasing in 
 time.  See https://sourceforge.net/p/autoplot/bugs/1326/
AggregatingDataSource( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> uri, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/DataSourceFactory.html">org.autoplot.datasource.DataSourceFactory</a> delegateFactory )
Creates a new instance of AggregatingDataSource

***
<a name="MSG_NO_FILES_FOUND"></a>
# MSG_NO_FILES_FOUND

message used when no files are found in the interval.

***
<a name="PARAM_AVAIL"></a>
# PARAM_AVAIL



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
<a name="getDataSet"></a>
# getDataSet
getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

read the data.  This supports reference caching.

### Parameters:
mon - a ProgressMonitor

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=getDataSet&unscoped_q=getDataSet">[search for examples]</a>

getDataSet( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> lviewRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> lresolution ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
***
<a name="getFsm"></a>
# getFsm
getFsm(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a>



### Returns:
org.das2.fsm.FileStorageModel


<a href="https://github.com/autoplot/dev/search?q=getFsm&unscoped_q=getFsm">[search for examples]</a>

***
<a name="getMetadata"></a>
# getMetadata
getMetadata( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

returns the metadata provided by the first delegate dataset.

### Parameters:
mon - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getMetadata&unscoped_q=getMetadata">[search for examples]</a>

***
<a name="getMetadataModel"></a>
# getMetadataModel
getMetadataModel(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/MetadataModel.html">org.autoplot.datasource.MetadataModel</a>



### Returns:
org.autoplot.datasource.MetadataModel


<a href="https://github.com/autoplot/dev/search?q=getMetadataModel&unscoped_q=getMetadataModel">[search for examples]</a>

***
<a name="getResolution"></a>
# getResolution
getResolution(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>



### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getResolution&unscoped_q=getResolution">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="getViewRange"></a>
# getViewRange
getViewRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

Getter for property viewRange.

### Returns:
Value of property viewRange.

<a href="https://github.com/autoplot/dev/search?q=getViewRange&unscoped_q=getViewRange">[search for examples]</a>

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
<a name="setFsm"></a>
# setFsm
setFsm( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a> fsm ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
fsm - a FileStorageModel

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setFsm&unscoped_q=setFsm">[search for examples]</a>

***
<a name="setParams"></a>
# setParams
setParams( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property args.

### Parameters:
params - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setParams&unscoped_q=setParams">[search for examples]</a>

***
<a name="setResolution"></a>
# setResolution
setResolution( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> resolution ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
resolution - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setResolution&unscoped_q=setResolution">[search for examples]</a>

***
<a name="setViewRange"></a>
# setViewRange
setViewRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> viewRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Setter for property viewRange.

### Parameters:
viewRange - New value of property viewRange.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setViewRange&unscoped_q=setViewRange">[search for examples]</a>

