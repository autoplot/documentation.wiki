# org.autoplot.pngwalk.ClickDigitizerQuick-n-dirty class for picking off points from images.  The ClickDigitizer knows how to 
 grab JSON metadata from the image (http://autoplot.org/richPng) and invTransform the pixel
 location to a dataset.
ClickDigitizer( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/PngWalkView.html">org.autoplot.pngwalk.PngWalkView</a> view )


***
<a name="dataToPixelTransform"></a>
# dataToPixelTransform
dataToPixelTransform( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> iplot, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> p ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

return the pixel coordinates for a given data coordinates.

### Parameters:
iplot - the plot number
<br>p - bundle of x and y data coordinates.

### Returns:
int[2] for the x and y pixel coordinates (0,0 is upper left).

<a href="https://github.com/autoplot/dev/search?q=dataToPixelTransform&unscoped_q=dataToPixelTransform">[search for examples]</a>

***
<a name="pixelToDataTransform"></a>
# pixelToDataTransform
pixelToDataTransform( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

return the coordinates for the click in data coordinates if the JSON
 Rich PNG metadata is available, or just the pixel coordinates if it
 is not, with the property "PlotNumber" indicating which plot number
 in the JSON is used.  The property "PlotNumber" 
 will be an integer equal -1 if the rich png metadata is not found,
 or zero or positive int for valid clicks.  If the x and y are not within
 a plot, then -1 is returned for the plot number.

### Parameters:
x - the horizontal pixel coordinate
<br>y - the vertical pixel coordinate, with 0 at the top.

### Returns:
two-element bundle QDataSet with PlotNumber property.  -1 
   indicates no plot found at the location, and -99 means no rich png data.

<a href="https://github.com/autoplot/dev/search?q=pixelToDataTransform&unscoped_q=pixelToDataTransform">[search for examples]</a>

pixelToDataTransform( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> iplot, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> y ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a><br>
