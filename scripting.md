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
result= abs( ds2- ds1 )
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
load data.  These might be called by a server and used to send numbers to a 
remote client.  These don't have the command "plot," for example, because the 
Autoplot application isn't running--just its libraries.  The other context is
the application context, and this has access to everything, including references
to the running application.  These can load dataset URIs making plots, respond
to mouse events, and create new plot rendering types.
