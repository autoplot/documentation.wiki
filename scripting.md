Purpose: Long awaited refresh of scripting documentation.

# Introduction to Scripting
Autoplot uses the programming language Jython to provide scripting.  This is like Python, using the same syntax, but is
based on the Java Virtual Machine rather than C-based libraries.  With scripting, the scientist can solve many common 
problems.  Some are simple, like we want to see what the ratio of two data sets looks like.  Others are more complex, 
like creating plots for each day of a ten-year mission.  There is no limit to what can be done with scripting, because all of Java is available along with the libraries available in Autoplot.

Autoplot's data handling library, QDataSet, is used to represent data.  This is used much like NumPy arrays, but along
with data, these arrays carry metadata like axis labels, timetags, and units.  Autoplot is used to easily load data into
this environment using the "getDataSet" command and data URIs.  For example, consider this script:

~~~~~
ds1= getDataSet( 'http://autoplot.org/data/image/Capture_00158.jpg?channel=greyscale' )
ds2= getDataSet( 'http://autoplot.org/data/image/Capture_00159.jpg?channel=greyscale' )
result= abs( ds2- ds1 )
~~~~~

It should be fairly clear what the script does.  It loads in two grayscale views of images, and then assigns the absolute difference to the variable "result."  This variable could then be plotted, for example, or we might look for the greatest difference. 
