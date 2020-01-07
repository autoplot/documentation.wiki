Purpose: Long awaited refresh of scripting documentation.

# Introduction to Scripting
Autoplot uses the programming language Jython to provide scripting.  This is 
like Python, using the same syntax, but is based on the Java Virtual Machine 
rather than C-based libraries.  With scripting, the scientist can solve many 
common problems.  Some are simple, like we want to see what the ratio of two 
data sets looks like.  Others are more complex, like creating plots for each 
day of a ten-year mission.  There is no limit to what can be done with 
scripting, because all of Java is available along with the libraries available
in Autoplot.

Autoplot's data handling library, QDataSet, is used to represent data.  This 
is used much like NumPy arrays, but along with data, these arrays carry 
metadata like axis labels, timetags, and units.  Autoplot is used to easily 
load data into this environment using the "getDataSet" command and data URIs.
For example, consider this script:

~~~~~
ds1= getDataSet( 'http://autoplot.org/data/image/Capture_00158.jpg?channel=greyscale' )
ds2= getDataSet( 'http://autoplot.org/data/image/Capture_00159.jpg?channel=greyscale' )
result= abs( ds2 - ds1 )
~~~~~

It should be fairly clear what the script does.  It loads in two grayscale
views of images, and then assigns the absolute difference to the variable 
"result."  This variable could then be plotted, for example, or we might look
for the greatest difference. 

# Script Editor
<img align="right" src="image/ScriptEditor.png" width="200">

Autoplot provides a editor GUI for working with scripts. Selecting
Options&rarr;Enable Feature&rarr;Script Panel will reveal a tab named "script"
where scripts may be entered and executed. The editor provides simple 
completions for this environment. To see completions, enter TAB or ctrl-space.

Note the completions use a trick to work, and that is to refactor the script to
an equivalent script which can be executed immediately. This works by reducing
the script to just imports, constructor calls, and to a number of routines
which are known to be quick. Of course this doesn't always work, but provides
pretty good results. However, because of this, some parts of the code can not
support completions, like callbacks from Java code (def boxSelected). It's also
possible that a constructor call is very slow, which would hang completions, but
this assumption has been effective. Last, there may be some side effects that
occur as well, like GUIs created. The completions are getting more attention
than before as many more people are using the editor, and this code is maturing.

The editor also has a control for the context where the script will be run.  You
may know already that there are two kinds of scripts: application context and
data source context.  Data source context scripts know only what's needed to
load data.  These might be called by a server and used to send data to a 
remote client.  These don't have the command "plot," for example, because the 
Autoplot application isn't running--just its libraries.  The other context is
the application context, and this has access to everything, including references
to the running application.  These can load dataset URIs making plots, respond
to mouse events, and create new plot rendering types.

# Data Source Context
Here scripts can load in data and return a new dataset (or datasets). This is 
the "data source context" and these are files that can be used as if they were 
datasets. If the above script were saved in the file 
"http://autoplot.org/data/imageDiff.jyds," then 
http://autoplot.org/data/imageDiff.jyds?result would refer to this dataset. 
(Note result is what's plotted by default.)
This allows scientists to publish operations done to data as well as data 
itself. Note these scripts are unaware of the Autoplot application, they can 
load and operate on data, but they cannot plot it. Commands available in this 
context are described below under the section "Ops."

Script examples: https://sourceforge.net/p/autoplot/code/HEAD/tree/autoplot/trunk/JythonDataSource/src/ 
and http://autoplot/cookbook#Scripting. 

These scripts are saved with the extension ".jyds" and like all Autoplot data
can reside on a web site so that anyone can use them from any where.

# Application Context
These scripts access the application itself. Take the following:

~~~~~
plot( 'vap+cdaweb:ds=AC_H2_MFI&id=Magnitude&timerange=2010-01-01' )
trs= generateTimeRanges( '$Y-$m-$d', '2010-January' )
for tr in trs:
   dom.timeRange= DatumRangeUtil.parseTimeRange(tr)
   writeToPng( '/tmp/%s.png' % tr )
~~~~~

This script would run the application through each day of the month January 
2010, making images of each day.  All commands are available in this context.

Examples are available at 
https://sourceforge.net/p/autoplot/code/HEAD/tree/autoplot/trunk/Autoplot/src/scripts/ 
and http://autoplot/cookbook#Scripting. 

This javadoc, https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/autoplot/ScriptContext.html,
describes the additional commands available in this Jython Application Context. 
Note the symbol "dom" is also available in Application Context scripts, and is
the state of the application canvas.

Application context scripts are saved with the extension ".jy" and scripts need
not be saved to disk to run.

# Getting Started
This document hopes to introduce scripting sufficiently that the scientist will
be enabled to understand scripts encountered and write scripts on their own.  
There are hundreds of commands available, and this section starts with a number
of commonly used commands to introduce scripting.

|Name |<div style='width:200px'>Description</div>|<div style='width:200px'>Example</div>|
|:----|:----|:----|
|getFile|retrieve a file to make it local to the machine|`print(getFile('http://autoplot.org/data/14MB.qds',monitor).length())`|
|getDataSet|load the URI into memory|`ds=getDataSet('http://autoplot.org/data/14MB.qds',monitor)`|
|ds.putProperty|set a property for the data|`ds.putProperty(QDataSet.TITLE,'14 MB of data')`|
|plot|plot the data set|`plot(ds,ytitle='14MB'`)|
|trim|trim the data to the indeces or range|`ds=trim(ds,datumRange('2000-01-19T01:00/2000-01-20T10:00'))`|
|where|return indeces where the condition is true|`r=where(ds.gt(1e5))`|
|sum|return the sum of the data|`print(sum(ds[where(ds.gt(1e5))]))`|
|reduceMax|return the maximum value found in rows of the dataset|`plot(reduceMax(ds,1))`|

You can try each of these commands interactively in the log console at the "AP>"
prompt, or
in the script panel.  If your console is not enabled, activate it with 
[menubar]&rarr;Options&rarr;Enable Feature&rarr;Log Console.  You will also want
to enable the script panel as well.

Here is an example script you can try:

~~~~~
ds=getDataSet('http://autoplot.org/data/14MB.qds',monitor)
r=where(ds.gt(1e5))
plot(ds[r],title='My Data')
~~~~~

The first line loads the data into the variable "ds" using the monitor.  When a
script is run, a number of variables are already defined, like monitor which is
a device for providing progress feedback.  The variable ds is a QDataSet, which
is like an array in any other language, but can also carry metadata and also
contains the time tags.

The second line uses the "where" command, which is much like the IDL where 
command, to return a list of indices showing where the condition is true.  Note
that ds is a two-index dataset, or "rank 2" dataset, containing measurements
for each time and energy of the dataset.  The variable "r" is also rank 2, but
the first index is for the count of true positions, and the second index is for
the number of indices.  So ds[r[0,0],r[0,1]] is the first value where the 
condition is true, and ds[r[-1,0],r[-1,1]] is the last.

The third command plots the subset of the data where the condition is true, 
using "My Data" for the title of the plot.

<img src="image/completions.png" width=300><br>
Tab completions are useful for looking up command documentation.  
