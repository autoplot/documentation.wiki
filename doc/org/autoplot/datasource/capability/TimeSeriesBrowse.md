# org.autoplot.datasource.capability.TimeSeriesBrowseThis capability allows DataSources that know how to produce data sets
 from a long time series to provide views of the DataSource for different
 times and resolutions.
 
 The getURI() method of the DataSource should return the original URI and
 getDataSet should return the original dataset.  getURI if TimeSeriesBrowse
 should return the URI for the range and resolution specified.

 Note DataSources providing this capability must insert CacheTags into the
 QDataSets they produce.
***
<a name="PROB_NO_TIMERANGE_PROVIDED"></a>
# PROB_NO_TIMERANGE_PROVIDED

problem message to use in reject when the timerange was not provided in the URI.

***
<a name="PROB_PARSE_ERROR_IN_TIMERANGE"></a>
# PROB_PARSE_ERROR_IN_TIMERANGE

problem message to use in reject when the timerange does not parse properly.

***
<a name="blurURI"></a>
# blurURI
blurURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the URI without the timeSeriesBrowse settings, for use in .vap files and where the 
 timerange is set elsewhere.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=blurURI&unscoped_q=blurURI">[search for examples]</a>

***
<a name="getTimeRange"></a>
# getTimeRange
getTimeRange(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

get the time range for the current view of the timeseries.  Note this 
 may not be the same as getTimeRange

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>


<a href="https://github.com/autoplot/dev/search?q=getTimeRange&unscoped_q=getTimeRange">[search for examples]</a>

***
<a name="getTimeResolution"></a>
# getTimeResolution
getTimeResolution(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a>

get the resolution for the current view of the timeseries.  Note this
 may not be the same as setTimeResolution.  Also, this may be null, indicating
 the native resolution is used.

### Returns:
org.das2.datum.Datum


<a href="https://github.com/autoplot/dev/search?q=getTimeResolution&unscoped_q=getTimeResolution">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the URI for the current time range and resolution.  This is also
 used to identify the dataset, so the same urls returned from here must
 return the same dataset!

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="setTimeRange"></a>
# setTimeRange
setTimeRange( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> dr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the time range for the desired view of the timeseries.

### Parameters:
dr - a DatumRange

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTimeRange&unscoped_q=setTimeRange">[search for examples]</a>

***
<a name="setTimeResolution"></a>
# setTimeResolution
setTimeResolution( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> d ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the resolution for the desired view of the timeseries.

### Parameters:
d - a Datum

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setTimeResolution&unscoped_q=setTimeResolution">[search for examples]</a>

***
<a name="setURI"></a>
# setURI
setURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> suri ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Added in effort to make it easier to set the timerange if we have a timerange already.  This
 allows the timerange part of the URI to be set without having to understand the rest of it.
 set the URI, and possibly the timerange part.

### Parameters:
suri - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setURI&unscoped_q=setURI">[search for examples]</a>

