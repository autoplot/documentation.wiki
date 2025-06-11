# QDataSet Schemes
QDataSet uses "Duck Typing", which is to say if it looks like a duck, it's a duck.  There's no strong typing which asserts that a QDataSet can only be interpreted in some way.  This section attempts to enumerate different types
and the properties they have.  See 
https://sourceforge.net/p/autoplot/code/HEAD/tree/autoplot/trunk/QDataSet/src/org/das2/qds/examples/Schemes.java which has codes demonstrating schemes and tests to see if a QDataSet satisfies a scheme.  Here is a list of schemes, which can be link targets elsewhere.

### Datum
rank==0<br>
* Digital - will display the string representation in the upper left corner of the plot
* Events List - will display a strike line at this location in x.

There is a Java object "Datum" for this type which is typically used.

### Datum Range
rank==1<br>length()==2<br>not a bundle<br>bins_0=min,max

* Digital - will display string rendering of the datum range.
* Events Bar - should display the interval in x.
There is a Java object "DatumRange" for this type which is typically used.

### Bounding Box 
rank==2<br>length()==2<br>length(1)==2 

* Bounds

### rank 2 waveform 
rank==2<br>has depend_0 which is the base time for each waveform<br>has depend_1 which are the offsets<br>depend_1 units are offset of depend_0 units

* Series
* Huge Scatter

### rank 3 waveform 
rank==3<br>each slice is rank 2 waveform 

* Series
* Huge Scatter

### rank 2 waveform rank 2 offsets 
like rank 2 waveform, but depend_1 is rank 2. 

* Series
* Huge Scatter (TODO: verify)

### time series 
has DEPEND_0<br>DEPEND_0 units are time locations

Almost any render plots this form, exceptions include PitchAngleDistributionRenderer

### spectrogram 
<img src='https://github.com/autoplot/documentation/blob/master/small_spectrogram.png' align='right'>
rank==2 or rank==3<br>not a bundle 

* spectrogram 

### complex spectrogram 

rank==3<br>
zeroth index is a "join" which just connects one or more simple spectrograms.

* spectrogram

### vector time series 
<img src='http://jfaden.net/~jbf/autoplot/renderings/VectorTimeSeries.sm.png' align='right'>
time series<br>rank==2<br>isQube<br>each component has same units 

* series by unbundling 

### color scatter 
<img src='http://jfaden.net/~jbf/autoplot/renderings/XYZData.png' align='right'>

rank==2<br>length(0)=3 

* color scatter

### events list 
rank==2<br>bundle<br>length(0)==3 or length(0)==4 
* events bar

### events list with colors 
<img src='https://github.com/autoplot/documentation/blob/master/20200123_191030_sm.png' align='right' alt='vap+dat:http://autoplot.org/autoplot/data/event/events.dat'>
rank==2<br>bundle<br>length(0)==4 

Example URI: vap+dat:http://autoplot.org/autoplot/data/event/events.dat

events bar

### composite image 
rank==3<br>
isQube<br>
DEPEND_0 is missing or uniform<br>
DEPEND_1 is missing or uniform<br>
length(0,0)=3 or length(0,0)=4 

RGBImageRenderer
Spectrogram by slicing

### rank 2 bundle data set
BUNDLE_1 is a dataset containing a description of each column.<br>
suppose BUNDLE_1 is called bds.<br>
bds.property(QDataSet.TITLE,0) is the title of the first dataset.<br>
bds.property(QDataSet.UNITS,0) is the units property.