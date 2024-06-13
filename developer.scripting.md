Purpose: We need a document describing commands available when
scripting. This will cover commands available when no imports are used.

Audience: Scientists and software people wanting to use Autoplot for
scripting.

Note: Some of the non-technical aspects of this page are being migrated
to [scripting](scripting "wikilink").

See also [scripting](scripting "wikilink"),
<http://autoplot.org/data/jyds>, and <http://autoplot.org/data/tools/>.
See also <https://github.com/autoplot/dev>, where many working scripts
have been developed.

Here's the Javadoc for Autoplot codes:
<http://www-pw.physics.uiowa.edu/~jbf/autoplot/javadoc2018/>

More scripts in the SVN repository:
[1](https://autoplot.svn.sourceforge.net/svnroot/autoplot/autoplot/trunk/Autoplot/src/scripts/)
(All scripts before and including areaSelect.py have been verified to
work with current DOM).

# Introduction to Scripting

Autoplot uses the popular language Python (actually Jython, which is
Java-based) to provide scripting for various applications. For example,
a script can load the data from two data sources and combine them to
make a new dataset. Scripts can also be used to run Autoplot
automatically, for example, to create a series of images called a
pngwalk. Autoplot creates the scripting environment where the user's
commands are executed, and adds useful commands to the environment.
Also, Autoplot's <em>data model</em>, or data representation, is adapted
so that arithmetic operators can be used directly on the data as if they
were number arrays in IDL or Matlab. (But unlike IDL and Matlab, they
carry with them descriptive metadata and physical units.)

For example, consider this script:

``` python
ds1= getDataSet( 'http://autoplot.org/data/image/Capture_00158.jpg?channel=greyscale' )
ds2= getDataSet( 'http://autoplot.org/data/image/Capture_00159.jpg?channel=greyscale' )
result= abs( ds2- ds1 )
```

It should be fairly clear what the script does: load in two grayscale
views of images, and then assign the absolute difference to the variable
result. This variable could then be plotted, for example, or we might
look for the greatest difference.

Scripting is used in two contexts: the Data Source Context and the
Application Context. In the "Data Source" context, the output of the
script is expected to be named `result` or `data`, and this script
variable is plotted in the canvas tab. In the "Application" context,
Jython commands may be used to manipulate the content of the canvas. The
command line argument "--script" allows scripts to be run in the
application context, so that new applications can be created.

## Script Editor

Autoplot provides a editor GUI for working with scripts. Selecting
Options-\>Enable Feature-\>Script Panel will reveal a tab named "script"
where scripts may be entered and executed. The editor provides simple
completions for this environment. To see completions, enter TAB or
ctrl-space. (Note TAB can use reset to the TAB character whitespace with
a preference.)

Note the completions use a trick to work, and that is to refactor the
script to an equivalent script which can be executed immediately. This
works by reducing the script to just imports and constructor calls, and
to a number of routines which are known to be quick. Of course this
doesn't always work, but provides pretty good results. However, because
of this, some parts of the code can not support completions, like
callbacks from Java code (def boxSelected). It's also possible that a
constructor call is very slow, which would hang completions, but this
assumption has been effective. Last, there may be some side effects that
occur as well, like GUIs created. The completions are getting more
attention than before as many more people are using the editor, and this
code is maturing. ![ScriptEditor.jpg](ScriptEditor.jpg
"ScriptEditor.jpg")

## Data Source Context

Here scripts can load in data and return a new dataset (or datasets).
This is the "data source context" and these are files that can be used
as if they were datasets. If the above script were saved in the file
"<http://www.autoplot.org/data/imageDiff.jyds>," then
<http://www.autoplot.org/data/imageDiff.jyds?result> would refer to this
dataset. This allows scientists to publish operations done to data as
well as data itself. Note these scripts are unaware of the Autoplot
application, they can load and operate on data, but they cannot plot it.
Commands available in this context are described below under the section
"Ops"

Script examples:
[2](https://autoplot.svn.sourceforge.net/svnroot/autoplot/autoplot/trunk/JythonDataSource/src/)
and [cookbook\#Scripting](cookbook#Scripting "wikilink").

## Application Context

These scripts access the application itself. Take for example the
following application:

`plot(&nbsp;'vap+cdaweb:ds=AC_H2_MFI&amp;id=Magnitude&amp;timerange=2010-01-01'&nbsp;)`  
`trs=&nbsp;generateTimeRanges(&nbsp;'$Y-$m-$d',&nbsp;'2010-January'&nbsp;)`  
`for&nbsp;tr&nbsp;in&nbsp;trs:`  
`&nbsp;&nbsp;&nbsp;dom.timeRange=&nbsp;DatumRangeUtil.parseTimeRange(tr)`  
`&nbsp;&nbsp;&nbsp;writeToPng(&nbsp;'/tmp/%s.png'&nbsp;%&nbsp;tr&nbsp;)`

This script would run the application through each day of the month
January 2010, making images of each day. All commands are available in
this context.

Examples are available at
[3](https://autoplot.svn.sourceforge.net/svnroot/autoplot/autoplot/trunk/Autoplot/src/scripts/)
and [cookbook\#Scripting](cookbook#Scripting "wikilink"). [This
javadoc](http://apps-pw.physics.uiowa.edu/hudson/job/autoplot-javadoc2017/lastSuccessfulBuild/artifact/doc/org/autoplot/ScriptContext.html)
describes the commands available in this Jython Application Context.

## Building Scripts

### Use of Progress Monitor

All scripts have a progress monitor that can be used to provide feedback
to users. This is the variable 'monitor' and is used like so:

`import&nbsp;java.lang.Thread`  
`monitor.setTaskSize(200)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;the&nbsp;number&nbsp;of&nbsp;steps&nbsp;(arbitary&nbsp;units)`  
`monitor.started()&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;the&nbsp;task&nbsp;is&nbsp;started.&nbsp;&nbsp;`  
  
`for&nbsp;i&nbsp;in&nbsp;xrange(200):`  
`&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;monitor.isCancelled()&nbsp;):&nbsp;break&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;if&nbsp;not&nbsp;called,&nbsp;the&nbsp;cancel&nbsp;button&nbsp;will&nbsp;be&nbsp;insensitive`  
`&nbsp;&nbsp;&nbsp;monitor.setProgressMessage('at&nbsp;%d'&nbsp;%&nbsp;i)&nbsp;&nbsp;&nbsp;#&nbsp;this&nbsp;describes&nbsp;actions&nbsp;done&nbsp;to&nbsp;perform&nbsp;the&nbsp;task.&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;monitor.setTaskProgress(i)`  
`&nbsp;&nbsp;&nbsp;java.lang.Thread.sleep(100);`  
  
`monitor.finished()&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;indicate&nbsp;the&nbsp;task&nbsp;is&nbsp;complete`

A well-written script will use the monitor to effectively convey
information to the user. Imagine the scientist is the CEO of a company,
and the script is the Manager of a process. The process is implemented
by a Worker. All three parties use the progress monitor. The Worker
calls setProgressMessage and setTaskProgress to convey the state of the
task. The Worker checks isCancelled to see if they can abort the
process. The Manager calls setLabel to convey the overall goal of the
progress. Typically Autoplot will play the role of the Manager, setting
the label "loading data" or "executing script", but it is acceptable for
the script to take on this role as well, since it can be more
descriptive.

### Getting Input

`s=&nbsp;getParam(&nbsp;'s',&nbsp;'deflt',&nbsp;'label&nbsp;to&nbsp;describe'&nbsp;)&nbsp;&nbsp;&nbsp;#&nbsp;gets&nbsp;a&nbsp;string&nbsp;parameter,&nbsp;with&nbsp;default&nbsp;value&nbsp;&quot;deflt&quot;`  
`f=&nbsp;getParam(&nbsp;'f',&nbsp;2.34,&nbsp;'label&nbsp;to&nbsp;describe'&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;gets&nbsp;a&nbsp;float&nbsp;parameter,&nbsp;with&nbsp;default&nbsp;value&nbsp;2.34`  
`i=&nbsp;getParam(&nbsp;'i',&nbsp;100,&nbsp;'array&nbsp;size'&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;gets&nbsp;an&nbsp;integer&nbsp;parameter.&nbsp;&nbsp;Be&nbsp;careful--user&nbsp;input&nbsp;of&nbsp;a&nbsp;real&nbsp;is&nbsp;truncated,&nbsp;so&nbsp;100&nbsp;is&nbsp;quite&nbsp;different&nbsp;than`  
`f=&nbsp;getParam(&nbsp;'f',&nbsp;100.0,&nbsp;'volume'&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;gets&nbsp;a&nbsp;float&nbsp;parameter.&nbsp;`  
`e=&nbsp;getParam(&nbsp;'e',&nbsp;'RBSPA',&nbsp;'spacecraft',&nbsp;[&nbsp;'RBSPA',&nbsp;'RBSPB'&nbsp;]&nbsp;)&nbsp;&nbsp;&nbsp;#&nbsp;enumeration&nbsp;with&nbsp;the&nbsp;values&nbsp;given`  
`b=&nbsp;getParam(&nbsp;'v',&nbsp;'F',&nbsp;'apply&nbsp;correction',&nbsp;[&nbsp;'T',&nbsp;'F'&nbsp;]&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;booleans&nbsp;are&nbsp;just&nbsp;enumerations&nbsp;with&nbsp;the&nbsp;values&nbsp;'T'&nbsp;and&nbsp;'F'`

![jydsEditor2.jyds.png](jydsEditor2.jyds.png "jydsEditor2.jyds.png")

Autoplot will look for this in scripts and automatically add to GUI. The
type is determined by the default value. Types are shown above, and
there are also "Datums" which are a physical quantity (like 5Hz),
"DatumRanges" which span a range from min datum to max datum, often used
for time ranges, "URIs" which locate data, and "URLs" which locate web
resources. Note files are not a type, and URLs can be used for this
purpose with the "file:" prefix.

This is mostly used for .jyds scripts that create new datasets, but all
script types can use this command. The jyds plugin creates a GUI by
simplifying the script to just getParam calls and trivial commands, so
please let us know if this is not working for you.

Enumerations are supported as well, where a list of possible values is
enumerated. For example:

`sensor=&nbsp;getParam(&nbsp;'sensor',&nbsp;'left',&nbsp;'sensor&nbsp;antenna',&nbsp;['left','right']&nbsp;)`

will get the parameter sensor, which can be either left or right (with
left as the default). When a GUI is created, a droplist of possible
values is used instead of a text entry field.

Last, booleans are allowed, and a checkbox is used when a GUI is
produced:

`correct=&nbsp;getParam(&nbsp;'correct',&nbsp;'T',&nbsp;'perform&nbsp;correction&nbsp;on&nbsp;the&nbsp;data',&nbsp;[&nbsp;'T',&nbsp;'F'&nbsp;]&nbsp;)`

Note you cannot use the result as a boolean in the Jython code. You must
compare it to 'T'.

Application-context scripts can use get param as well. When the execute
button is pressed the default values are used, but when shift-Execute is
pressed a dialog for controlling the parameters is shown. Scripts can be
run from the command line as well, and would look like:

`java&nbsp;-cp&nbsp;autoplot.jar&nbsp;org.autoplot.JythonMain&nbsp;/tmp/myscript.jy&nbsp;sensor=right&nbsp;correct=T`

or if the Autoplot GUI is needed:

`java&nbsp;-cp&nbsp;autoplot.jar&nbsp;org.autoplot.AutoplotUI&nbsp;--script&nbsp;/tmp/myscript.jy&nbsp;sensor=right&nbsp;correct=T`

Positional arguments are read in as arg\_1, arg\_2, etc.

#### Creating a GUI from a script

Autoplot works by making a simplified version of the script, and then
running it with getParam replaced with a function that tallies the
calls. This trick causes confusion when sometimes functions can be used
and sometimes not. These functions can be used:

`&nbsp;&quot;range&quot;,&nbsp;&quot;xrange&quot;,&nbsp;&quot;getParam&quot;,&nbsp;&quot;lower&quot;,&nbsp;&quot;upper&quot;`

so

`&nbsp;x=&nbsp;getParam(&nbsp;'sc',&nbsp;1,&nbsp;'spacecraft&nbsp;ID&quot;,&nbsp;range(40)&nbsp;)`

works, but this won't:

`&nbsp;x=&nbsp;getParam(&nbsp;'sc',&nbsp;1,&nbsp;'spacecraft&nbsp;ID&quot;,&nbsp;findgen(40)&nbsp;)`

#### Finer control of Parameters

Finer controls can be used when the fourth argument to getParam is a
dictionary. For example,

`x=&nbsp;getParam(&nbsp;'sc',&nbsp;1,&nbsp;'spacecraft&nbsp;ID',&nbsp;{&nbsp;'labels':['rbsp-a','rbsp-b'],&nbsp;'values':[1,2]&nbsp;}&nbsp;)`

allows additional labels to be added to the selections. You can also
have examples, using:

`x=&nbsp;getParam(&nbsp;'name',&nbsp;'Jim',&nbsp;'Operator&nbsp;Name',&nbsp;{&nbsp;'examples':['Jim','Terry','Sally']&nbsp;}&nbsp;)`

Other constaints will be coming, like minimum and maximum values for
numeric data.

### Handling Exceptions

Often a process will typically execute, but we know exceptional cases
may occur and we want to invoke special code to handle them. For
example, we may open a sequence of files, and if one is misformatted, we
want to log it to a file and carry on with processing other files.

In Jython we use try/exception blocks, something like:

`try:&nbsp;`  
`&nbsp;&nbsp;plot(&nbsp;uri&nbsp;)`  
`&nbsp;&nbsp;writeToPng(&nbsp;'/tmp/pngs/%s.png'&nbsp;%&nbsp;uri&nbsp;)`  
`except&nbsp;Exception,&nbsp;ex:`  
`&nbsp;&nbsp;ERROR.write(&nbsp;'#&nbsp;unable&nbsp;to&nbsp;plot&nbsp;'&nbsp;+&nbsp;uri&nbsp;+&nbsp;'&nbsp;because&nbsp;of&nbsp;'&nbsp;+&nbsp;str(ex)&nbsp;)`

Note most of the functions called are actually Java procedures and throw
Java exceptions. Unfortunately, the Jython catch needs a second catch
for Java exceptions, and a second `except` block is needed:

`try:&nbsp;`  
`&nbsp;&nbsp;plot(&nbsp;uri&nbsp;)`  
`&nbsp;&nbsp;writeToPng(&nbsp;'/tmp/pngs/%s.png'&nbsp;%&nbsp;uri&nbsp;)`  
`except&nbsp;Exception,&nbsp;ex:`  
`&nbsp;&nbsp;ERROR.write(&nbsp;'#&nbsp;unable&nbsp;to&nbsp;plot&nbsp;'&nbsp;+&nbsp;uri&nbsp;+&nbsp;'&nbsp;because&nbsp;of&nbsp;'&nbsp;+&nbsp;str(ex)&nbsp;)`  
`except&nbsp;java.lang.Exception,&nbsp;ex:`  
`&nbsp;&nbsp;ERROR.write(&nbsp;'#&nbsp;unable&nbsp;to&nbsp;plot&nbsp;'&nbsp;+&nbsp;uri&nbsp;+&nbsp;'&nbsp;because&nbsp;of&nbsp;'&nbsp;+&nbsp;str(ex)&nbsp;)`

Or, if you don't need to inspect the exception:

`try:&nbsp;`  
`&nbsp;&nbsp;plot(&nbsp;uri&nbsp;)`  
`&nbsp;&nbsp;writeToPng(&nbsp;'/tmp/pngs/%s.png'&nbsp;%&nbsp;uri&nbsp;)`  
`except:`  
`&nbsp;&nbsp;ERROR.write(&nbsp;'#&nbsp;unable&nbsp;to&nbsp;plot&nbsp;'&nbsp;+&nbsp;uri&nbsp;)`

#### Throwing (or Raising) Exceptions

Sometimes we want our process to stop and let the user know that
something went wrong, so we throw an exception. This is done like so:

`if&nbsp;(&nbsp;ds.length()==0&nbsp;):`  
`&nbsp;&nbsp;raise&nbsp;Exception(&quot;Dataset&nbsp;is&nbsp;empty&quot;)`

### Adding to the Tools menu

Application-context scripts can be added to the Autoplot GUI by adding
them to HOME/autoplot\_data/putting them in the
HOME/autoplot\_data/bookmarks/tools.xml, which can be added graphically
with Tools-\>"Manage and Browse Tools", and when a tool is run for the
first time a dialog showing the script and its control panel also has a
checkbox for adding the script to the Tools menu.

&lt;http://autoplot.org/data/tools/&gt;`&nbsp;shows&nbsp;some&nbsp;example&nbsp;scripts.`

### PWD is often defined

PWD is allowed in scripts to refer to folder containing the script. This
is a string containing the URI location of the script, be it on a local
hard drive or a remote web folder. This will always end with a slash,
and will often start with "<http://>" or "<file://>". The script editor
tab allows a script to be composed without saving it to a file. In this
case PWD is not defined.

# Commands

These are commands that are available to scripts in Autoplot. Autoplot's
scripting environment is Jython (Python in Java) with a set of codes
that are automatically imported to keep scripts simple.

The Java types that each command takes are indicated, because it's
easier to produce this document and if these commands are used in Java
instead if Jython, the types must be followed. Jython is able to make
some conversions to correctly combine data.

# Application Context Commands

These are extra commands that are added when running in the script
context that control the Autoplot application itsself, such as
writeToPng. These commands are not available in JythonDataSources (Data
Source Context), which load data to make a new data set.

## getViewWindow

`public&nbsp;static&nbsp;java.awt.Window&nbsp;getViewWindow()`

return the Window for the application, to be used for dialogs. See
createGui(), which creates the view.

## setCanvasSize

`public&nbsp;static&nbsp;void&nbsp;setCanvasSize(int&nbsp;width,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;height)`

set the size of the canvas. This is only used when the GUI is not used,
and in headless mode, otherwise the GUI controls the size of the canvas.

Parameters:

  - width - the width of the canvas
  - height - the height of the canvas

<div id="plot">

</div>

## plot

A number of plot commands are available.

### plot the URI

`public&nbsp;static&nbsp;void&nbsp;plot(java.lang.String&nbsp;surl)`

bring up the autoplot with the specified URL.

Parameters:

  - surl - a URI or vap file

### plot one URI against another

`public&nbsp;static&nbsp;void&nbsp;plot(java.lang.String&nbsp;surl1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;surl2)`

plot one URI against another. No synchronization is done, so beware.
Introduced for testing non-time axis TSBs.

Parameters:

  - surl1 - the independent variable dataset (generally used for X)
  - surl2 - the dependent variable dataset (generally used for Y, but
    can be rank 2).

### plot the URI at position

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;surl)`

bring up the autoplot with the specified URL. This may be a little
confusing, because it replaces the datasource with the given number,
which would typically correspond to the position on the page.

Parameters:

  - chNum - the data source number to reset the URI.
  - surl - a URI to use

### plot the URI at position with this label

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;label,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;surl)`

bring up the autoplot with the specified URL.

Parameters:

  - chNum - the data source number to reset the URI.
  - label - for the plot.
  - surl - a URI to use

### plot this dataset

`public&nbsp;static&nbsp;void&nbsp;plot(org.virbo.dataset.QDataSet&nbsp;ds)`

plot the dataset in the first dataSource node.

Parameters:

  - ds - QDataSet to plot

### plot one dataset against another

`public&nbsp;static&nbsp;void&nbsp;plot(org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y)`

plot the dataset in the first dataSource node.

Parameters:

  - x - QDataSet for the independent parameter
  - y - QDataSet for the dependent parameter

### plot one dataset Z against X and Y

`public&nbsp;static&nbsp;void&nbsp;plot(org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;z)`

plot the dataset in the first dataSource node.

Parameters:

  - x - QDataSet for the independent parameter for the X values
  - y - QDataSet for the independent parameter for the Y values
  - z - Rank 1 or Rank 2 QDataSet for the dependent parameter

### plot one dataset in this position

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;ds)`

plot the dataset in the specified dataSource node.

Parameters:

  - ds - dataset to plot.

### plot one dataset against another in this position

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y)`

plot the dataset in the specified dataSource node.

Parameters:

  - x - QDataSet for the independent parameter for the X values
  - y - QDataSet for the independent parameter for the Y values

### plot one dataset Z against X and Y in this position

public static void plot(int chNum,

`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;z)`

plot the dataset in the specified dataSource node.

Parameters:

  - x - QDataSet for the independent parameter for the X values
  - y - QDataSet for the independent parameter for the Y values
  - z - Rank 1 or Rank 2 QDataSet for the dependent parameter

### plot this URI at this position

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;label,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;ds)`

bring up the autoplot with the dataset

Parameters:

  - chNum - the data source number to reset the URI.
  - label - for the plot.
  - ds - the dataset to use.

### plot X vs Y with this label at this position

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;label,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y)`

plot the dataset in the specified dataSource node.

Parameters:

  - x - QDataSet for the independent parameter for the X values
  - y - QDataSet for the independent parameter for the Y values

### plot one dataset Z against X and Y in this position with this label

`public&nbsp;static&nbsp;void&nbsp;plot(int&nbsp;chNum,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;label,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;y,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.virbo.dataset.QDataSet&nbsp;z)`

plot the dataset in the specified dataSource node.

Parameters:

  - label - the label for the dependent parameter
  - x - QDataSet for the independent parameter for the X values
  - y - QDataSet for the independent parameter for the Y values
  - z - Rank 1 or Rank 2 QDataSet for the dependent parameter

## plotx

The plotx command is now just "plot".

The plotx command is an experimental plot command that is written for
use only in the Jython environment.

`xx=&nbsp;linspace(&nbsp;0,&nbsp;4*PI,&nbsp;100&nbsp;)`  
`yy=&nbsp;sin(&nbsp;xx&nbsp;)`  
`plotx(&nbsp;xx,&nbsp;yy,&nbsp;title='sin'&nbsp;)`

Its control tries to match IDL's plot command, with named parameters
like:

`xtitle&nbsp;ytitle&nbsp;ztitle&nbsp;&nbsp;='Label'&nbsp;the&nbsp;label&nbsp;for&nbsp;each&nbsp;axis`  
`xlog&nbsp;ylog&nbsp;zlog&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=True&nbsp;for&nbsp;log&nbsp;plots`  
`yrange&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=[-10,10]&nbsp;`  
`title&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;='Title'&nbsp;title&nbsp;for&nbsp;the&nbsp;plot`  
`renderType&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;='scatter',&nbsp;'series',&nbsp;'nnSpectrogram',&nbsp;etc.`  
`symsize&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=5.0&nbsp;symbol&nbsp;size&nbsp;in&nbsp;pixels`  
`linewidth&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=3.0&nbsp;line&nbsp;thickness&nbsp;in&nbsp;pixels`  
`color&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;='0xFF0000'&nbsp;or&nbsp;'RED'`  
`symbol&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;='STAR',&nbsp;'CROSS',&nbsp;'TRIANGLES',&nbsp;'EXES',&nbsp;'DIAMONDS'`

## dataset

The dataset command takes its argument and converts it to a QDataSet,
the internal model. For example, dataset(\[1,2,3\],units='s') takes the
Jython array and makes a rank 1 QDataSet with three elements, with
metadata indicating its units are seconds. Other metadata can be
specified:

`title&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;title&nbsp;if&nbsp;plotted`  
`label&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;left-side&nbsp;label,&nbsp;or&nbsp;spectrogram&nbsp;label&nbsp;if&nbsp;plotted`  
`name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;internal&nbsp;identifier,&nbsp;and&nbsp;Jython-safe&nbsp;name&nbsp;for&nbsp;the&nbsp;data`  
`units&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;units&nbsp;for&nbsp;the&nbsp;data.`  
`validMin&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;extent&nbsp;for&nbsp;valid&nbsp;data`  
`validMax&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;extent&nbsp;for&nbsp;valid&nbsp;data`  
`typicalMin&nbsp;&nbsp;=&nbsp;suggestions&nbsp;for&nbsp;axis&nbsp;range`  
`typicalMax&nbsp;&nbsp;=&nbsp;suggestions&nbsp;for&nbsp;axis&nbsp;range`  
`scaleType&nbsp;&nbsp;&nbsp;=&nbsp;'log'&nbsp;or&nbsp;'linear'&nbsp;suggestion&nbsp;for&nbsp;axis&nbsp;type`

Note these are converted to the proper type for the property. For
example, when the string 's' is used for the units, internally it is
converted to the canonical representation of the unit (Units.seconds)

## setStatus

`public&nbsp;static&nbsp;void&nbsp;setStatus(java.lang.String&nbsp;message)`

set the autoplot status bar string. Use the prefixes "busy:", "warning:"
and "error:" to set icons.

Parameters:

  - message - message to display, possibly with "busy:" "warning:" or
    "error:" prefix.

## addTab

`public&nbsp;static&nbsp;void&nbsp;addTab(java.lang.String&nbsp;label,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;javax.swing.JComponent&nbsp;c)`

add a tab to the running application. A new tab will be added with the
label.

Parameters:

  - label - the label for the component.
  - c - the component to add.

## setRenderStyle

`public&nbsp;static&nbsp;void&nbsp;setRenderStyle(java.lang.String&nbsp;name)`

  - Set the style used to render the data using a string identifier:
    spectrogram, series, scatter, histogram, fill\_to\_zero, digital

Parameters:

  - name - string name of the plot style.

## peekAt

`public&nbsp;static&nbsp;void&nbsp;peekAt(java.lang.Object&nbsp;o)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;throws&nbsp;java.io.IOException`

This is intended to be used with a debugger. The developer should put a
breakpoint at the out.write statement, and then call peekAt from the
script.

Parameters:

  - o - any object we want to look at.

## writeToPng

`public&nbsp;static&nbsp;void&nbsp;writeToPng(java.lang.String&nbsp;filename)`

write out the current canvas to a png file. TODO: bug 3113441: this has
issues with the size. It's coded to get the size from the DOM, but if it
is fitted and has a container it must get size from the container. Use
writeToPng( filename, width, height ) instead for now. See
writeToPdf(String filename), which appears to have a fix for this that
would affect how this is resolved.

Parameters:

  - filename - The name of a local file

## writeToPng

`public&nbsp;static&nbsp;void&nbsp;writeToPng(java.lang.String&nbsp;filename,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;width,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;height)`

write out the current canvas to a png file. TODO: bug 3113441: this has
issues with the size. It's coded to get the size from the DOM, but if it
is fitted and has a container it must get size from the container. Use
writeToPng( filename, width, height ) instead for now. See
writeToPdf(String filename), which appears to have a fix for this that
would affect how this is resolved.

Parameters:

  - filename - The name of a local file
  - width - the width in pixels of the png
  - height - the height in pixels of the png

## writeToPng

`public&nbsp;static&nbsp;void&nbsp;writeToPng(java.io.OutputStream&nbsp;out)`

write out the current canvas to stdout. This is introduced to support
servers. TODO: this has issues with the size. See writeToPng(filename).

Parameters:

  - OutputStream - out

## writeToPdf

`public&nbsp;static&nbsp;void&nbsp;writeToPdf(java.lang.String&nbsp;filename)`

write out the current canvas to a pdf file. TODO: this has issues with
the size. See writeToPng(filename). It looks like this might be handled
here

Parameters:

  - filename - the local file to write the file.

## writeToPdf

`public&nbsp;static&nbsp;void&nbsp;writeToPdf(java.io.OutputStream&nbsp;out)`

write out the current canvas to a pdf to the output stream. This is to
support servers. TODO: this has issues with the size. See
writeToPng(filename). It looks like this might be handled here

Parameters:

  - out - the OutputStream

## writeToBufferedImage

`public&nbsp;static&nbsp;java.awt.image.BufferedImage&nbsp;writeToBufferedImage(Application&nbsp;applicationIn)`

creates a BufferedImage from the provided DOM. This blocks until the
image is ready. TODO: this has issues with the size. See
writeToPng(filename). It looks like this might be handled here

Parameters:

  - applicationIn -

## getTimeRangesFor

`public&nbsp;static&nbsp;java.lang.String[]&nbsp;getTimeRangesFor(java.lang.String&nbsp;surl,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;timeRange,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;format)`

return an array of URLs that match the spec for the time range provided.
For example,

`uri=&nbsp;'`&lt;http://cdaweb.gsfc.nasa.gov/istp_public/data/polar/hyd_h0/$Y/po_h0_hyd_$Y$m$d_v01.cdf?ELECTRON_DIFFERENTIAL_ENERGY_FLUX&gt;`'`  
`xx=&nbsp;getTimeRangesFor(&nbsp;uri,&nbsp;'2000-jan',&nbsp;'$Y-$d-$m'&nbsp;)`  
`for&nbsp;x&nbsp;in&nbsp;xx:`  
`&nbsp;&nbsp;&nbsp;print&nbsp;x`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`

This is also available in the Data Source Context (.jyds files).

Parameters:

  - surl - an Autoplot uri with an aggregation specifier.
  - timeRange - a string that is parsed to a time range, such as "2001"
  - format - format for the result, such as "%Y-%m-%d"

Returns:

  - a list of URLs without the aggregation specifier.

## generateTimeRanges

`public&nbsp;static&nbsp;java.lang.String[]&nbsp;generateTimeRanges(java.lang.String&nbsp;spec,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;srange)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;throws&nbsp;java.text.ParseException`

Given a spec to format timeranges and a range to contain each timerange,
produce a list of all timeranges covering the range formatted with the
spec. For example, generateTimeRanges( "%Y-%m-%d", "Jun 2009" ) would
result in 2009-06-01, 2009-06-02, ..., 2009-06-30.

This is also available in the Data Source Context (.jyds files).

Parameters:

  - spec - such as "%Y-%m". Note specs like "%Y%m" will not be parsable.
  - srange - range limiting the list, such as "2009"

Returns:

  - a string array of formatted time ranges, such as \[ "2009-01",
    "2009-02", ..., "2009-12" \]

## setTitle

`public&nbsp;static&nbsp;void&nbsp;setTitle(java.lang.String&nbsp;title)`

set the title of the focus plot.

Parameters:

  - title -

## createGui

`public&nbsp;static&nbsp;void&nbsp;createGui()`

create a model with a GUI presentation layer. If the GUI is already
created, then this does nothing.

## getApplicationModel

`public&nbsp;static&nbsp;ApplicationModel&nbsp;getApplicationModel()`

returns the internal application model (the object that does all the
business). This provides access to the internal model for power users.
Note the applicationModel provides limited access, and the DOM now
provides full access to the application.

Returns:

  - ApplicationModel object

## isModelInitialized

`public&nbsp;static&nbsp;boolean&nbsp;isModelInitialized()`

provide way to see if the model is already initialized (e.g. for clone
application)

Returns:

  - true if the model is already initialized.

## bind

`public&nbsp;static&nbsp;void&nbsp;bind(java.lang.Object&nbsp;src,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;srcProp,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.Object&nbsp;dst,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;dstProp)`

binds two bean properties together. Bindings are bidirectional, but the
initial copy is from src to dst. In MVC terms, src should be the model
and dst should be a view. The properties must fire property change
events for the binding mechanism to work. Example:

`bind(&nbsp;dom.plots[0],&nbsp;&quot;title&quot;,&nbsp;dom.plots[0].getYaxis(),&nbsp;&quot;label&quot;&nbsp;)`  
`dom.plots[0].title=&nbsp;'My&nbsp;Data'`

Parameters:

  - src - java bean such as model.getPlotDefaults()
  - srcProp - a property name such as "title"
  - dst - java bean such as model.getPlotDefaults().getXAxis()
  - dstProp - a property name such as "label"

## dumpToQStream

`public&nbsp;static&nbsp;void&nbsp;dumpToQStream(org.virbo.dataset.QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.io.OutputStream&nbsp;out,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boolean&nbsp;ascii)`  

serializes the dataset to a QStream, a self-documenting, streaming
format useful for moving datasets.

`ds=&nbsp;getDataSet('`&lt;http://autoplot.org/data/somedata.cdf?BGSEc&gt;`')`  
`from&nbsp;java.lang&nbsp;import&nbsp;System`  
`dumpToQStream(&nbsp;ds,&nbsp;System.out,&nbsp;True&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`

Parameters:

  - ds - The dataset to stream. Note all schemes should be streamable,
    but some bugs exist that may prevent this.
  - output - stream, such as "System.out"
  - ascii - use ascii transfer types, otherwise binary are used.

## dumpToDas2Stream

`public&nbsp;static&nbsp;void&nbsp;dumpToDas2Stream(org.virbo.dataset.QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boolean&nbsp;ascii)`

serializes the dataset to a das2stream, a well-documented, open,
streaming data format. (that's a joke.) Das2Streams are the legacy
stream format used by the Plasma Wave Groups's server, and can serialize
a limited set of QDataSets. QStreams were introduced to allow streaming
of any QDataSet, see dumpToQStream. Currently, to keep the channel open,
the stream is created in a buffer and then the buffer is sent. TODO:
write a stream-producing code that doesn't close the output stream.
(TODO: does it still do this?)

Parameters:

  - ds - QDataSet
  - ascii - use ascii transfer types, otherwise binary are used.

## dumpToDas2Stream

`public&nbsp;static&nbsp;void&nbsp;dumpToDas2Stream(org.virbo.dataset.QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;file,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boolean&nbsp;ascii)`

serializes the dataset to a das2stream, a well-documented, open,
streaming data format. (that's a joke.) Currently, to keep the channel
open, the stream is created in a buffer and then the buffer is sent.
TODO: write a stream-producing code that doesn't close the output
stream.

Parameters:

  - ds -
  - file - the file target for the stream.
  - ascii - use ascii transfer types.

## formatDataSet

`public&nbsp;static&nbsp;void&nbsp;formatDataSet(org.virbo.dataset.QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;file)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;throws&nbsp;java.lang.Exception`

Export the data into a format implied by the filename extension. See the
export data dialog for additional parameters available for formatting.
For example:

`ds=&nbsp;getDataSet('`&lt;http://autoplot.org/data/somedata.cdf?BGSEc&gt;`')`  
`formatDataSet(&nbsp;ds,&nbsp;'vap+dat:`&lt;file:/home/jbf/temp/foo.dat?tformat=minutes&amp;format=6.2f&gt;`')`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`

Parameters:

  - ds - QDataSet
  - file - local file name that is the target, and optionally contains
    format-specific parameters, described below.

### parameters

These parameters are format-specific, and are appended with file?params.
For example,
formatDataSet(ripplesTimeSeries(20),'/tmp/data.dat?header=rich')

#### ascii

  - header=rich format with rich ascii headers
  - tformat=Millisecond the resolution of timetags
  - format=%5.2f for format specifier for non-timetags.

#### CDF

  - type=float use floats to store data
  - timeType=epoch use legacy Epoch data, instead of TT2000.
  - append=T open and insert the data, so that multiple parameters live
    in one file, instead of writing a new file.

#### qds, d2s

  - type=binary use binary instead of ascii transfer types.

#### HDF5

  - type=float use floats to store data
  - \!\!TODO: does ISTP work?

#### wav

  - scale=T scale the data to use the dynamic range

#### bin

  - type=float use floats to store data
  - byteOrder=big use big-endian floats instead of little-endian.

## getDocumentModel

`public&nbsp;static&nbsp;Application&nbsp;getDocumentModel()`

get the document model (DOM). This may initialize the model, in which
case defaults like the cache directory are set.

## save

`public&nbsp;static&nbsp;void&nbsp;save(java.lang.String&nbsp;filename)`

save the current state as a .vap file

Parameters:

  - filename - local file where the vap should be saved.

## getCompletions

`public&nbsp;static&nbsp;java.lang.String[]&nbsp;getCompletions(java.lang.String&nbsp;file)`

return a list of completions. I was talking to Tom N. who was looking
for this to get a list of CDF variables, and realized this would be
useful in the IDL context as well as python scripts. This will perform
the completion for where the carot is at the end of the string.

This is also available in the Data Source Context (.jyds files).

Parameters:

  - file, - for example "<http://autoplot.org/data/somedata.cdf>?"

Returns:

  - list of completions, containing the entire URI.

## load

`public&nbsp;static&nbsp;void&nbsp;load(java.lang.String&nbsp;filename)`

load the .vap file. This is implemented by calling plot on the URI.

Parameters:

  - filename - the vap file to load

## reset

`public&nbsp;static&nbsp;void&nbsp;reset()`

reset the application to its initial state.

## setLayout

`public&nbsp;static&nbsp;void&nbsp;setLayout(&nbsp;nrows&nbsp;)&nbsp;`  
`public&nbsp;static&nbsp;void&nbsp;setLayout(&nbsp;nrows,&nbsp;ncolumns&nbsp;)&nbsp;`

reset to a multi-plot layout.

## fixLayout

`public&nbsp;static&nbsp;void&nbsp;fixLayout(&nbsp;&nbsp;)&nbsp;`

remove empty gaps in the plot.

## close

`protected&nbsp;static&nbsp;void&nbsp;close()`

called when the application closes so if we reopen it will be in a good
state.

# Ops

These are QDataSet operators imported from org.virbo.dsops.Ops.
Parenthesis enclosing an operator indicate the operator is overloaded to
this function, so for example a.add(b) is usually replaced with a+b.

Note that there's a bit of "coercion" supported to make two dataset
arguments have the same geometry. For example, you can add two
10-element rank 1 datasets, but you can also add a 10-element rank 1
dataset to a rank 0 dataset. In other words, \[1,2,3,4\]+\[1,1,1,1\] is
equivalent to \[1,2,3,4\] + 1 because the 1 is coerced to \[1,1,1,1\].
Also Python arrays and numbers are automatically converted to QDataSets.
Note a dataset must sometimes be explicitly made, and to force python to
coerce to it, use the dataset() command to convert it:

`print&nbsp;[1,2,3,4]`  
`print&nbsp;dataset([1,2,3,4])&nbsp;&nbsp;`  
`print&nbsp;total(dataset([1,2,3,4]))`  
`print&nbsp;total(2&nbsp;+&nbsp;dataset([1,2,3,4])&nbsp;)`  
`#(This&nbsp;is&nbsp;in&nbsp;the&nbsp;autoplot2011&nbsp;version&nbsp;only.)`

## abs

`public&nbsp;static&nbsp;QDataSet&nbsp;abs(QDataSet&nbsp;ds1)`

element-wise abs. For vectors, this returns the length of each element.
Note jython conflict needs to be resolved.

Parameters:

  - ds1 -

Returns:

## accum

`public&nbsp;static&nbsp;QDataSet&nbsp;accum(QDataSet&nbsp;accumDs,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds)`

return an array that is the running sum of each element in the array,
starting with the value accum. Result\[i\]= accum + total( ds\[0:i+1\] )

Parameters:

  - accum - the initial value of the running sum. Last value of Rank 0
    or Rank 1 dataset is used, or may be null.
  - ds - each element is added to the running sum

Returns:

  - the running of each element in the array.

See Also:

  - diff

## accum

`public&nbsp;static&nbsp;QDataSet&nbsp;accum(QDataSet&nbsp;ds)`

return an array that is the running sum of each element in the array,
starting with the value accum. Result\[i\]= total( ds\[0:i+1\] )

Parameters:

  - ds - each element is added to the running sum

Returns:

  - the running sum of each element in the array.

See Also:

  - diff

## acos

`public&nbsp;static&nbsp;QDataSet&nbsp;acos(QDataSet&nbsp;ds)`

element-wise arccos.

Parameters:

  - ds -

Returns:

## add (+)

`public&nbsp;static&nbsp;QDataSet&nbsp;add(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

add the two datasets have the same geometry.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## and

`public&nbsp;static&nbsp;QDataSet&nbsp;and(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise logical and function. non-zero is true, zero is false.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## asin

`public&nbsp;static&nbsp;QDataSet&nbsp;asin(QDataSet&nbsp;ds)`

element-wise arcsin.

Parameters:

  - ds -

Returns:

## atan

`public&nbsp;static&nbsp;QDataSet&nbsp;atan(QDataSet&nbsp;ds)`

element-wise atan.

Parameters:

  - ds -

Returns:

## atan2

`public&nbsp;static&nbsp;QDataSet&nbsp;atan2(QDataSet&nbsp;dsy,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;dsx)`

element-wise atan2, 4-quadrant atan.

Parameters:

  - dsy -
  - dsx -

Returns:

## autoHistogram

`public&nbsp;static&nbsp;QDataSet&nbsp;autoHistogram(QDataSet&nbsp;ds)`

One pass auto-scaling histogram. See also histogram.

Parameters:

  - ds -

Returns:

## boxcar

`public&nbsp;static&nbsp;QDataSet&nbsp;boxcar(QDataSet&nbsp;ds,&nbsp;int&nbsp;size)&nbsp;`

run boxcar average over the dataset, returning a dataset of same
geometry. Points near the edge are simply copied from the source
dataset. The result dataset contains a property "weights" that is the
weights for each point.

Parameters:

  - ds - rank 1 dataset
  - size - size of the boxcar

Returns:

  - dataset

## bundle

`public&nbsp;static&nbsp;QDataSet&nbsp;bundle(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

bundle the two datasets, adding if necessary a bundle dimension. This
will try to bundle on the second dimension, unlike join. This will also
isolate the semantics of bundle dimensions as it's introduced.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## ceil

`public&nbsp;static&nbsp;QDataSet&nbsp;ceil(QDataSet&nbsp;ds1)`

element-wise ceil function.

Parameters:

  - ds1 -

Returns:

## circle

`public&nbsp;static&nbsp;QDataSet&nbsp;circle(double&nbsp;radius)`  
`public&nbsp;static&nbsp;QDataSet&nbsp;circle(String&nbsp;radius)`  
`public&nbsp;static&nbsp;QDataSet&nbsp;circle(QDataSet&nbsp;radius)`

return a dataset with X and Y forming a circle, introduced as a
convenient way to indicate planet location.

Parameters:

  - radius the radius, a rank 0 dataset, maybe with units, or a string
    parsed into a rank 0 dataset.

Returns:

  - QDataSet that when plotted is a circle.

## collapse0

`public&nbsp;static&nbsp;QDataSet&nbsp;collapse0(QDataSet&nbsp;ds)`

reduce the dataset rank by averaging data over the 0th dimension. If
there is fill in the reduction, then the result is fill.

## collapse1

reduce the dataset rank by averaging data over the 1st dimension. If
there is fill in the reduction, then the result is fill.

## collapse2

reduce the dataset rank by averaging data over the 2nd dimension. If
there is fill in the reduction, then the result is fill.

## collapse3

reduce the dataset rank by averaging data over the 3rd dimension. If
there is fill in the reduction, then the result is fill.

## concatenate

`public&nbsp;static&nbsp;QDataSet&nbsp;concatenate(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

concatenates the two datasets together, appending the datasets on the
zeroth dimension. The two datasets must be QUBES have similar geometry
on the higher dimensions. If one of the datasets is rank 0 and the
geometry of the other is rank 1, then the lower rank dataset is promoted
before appending. If the first dataset is null and the second is
non-null, then return the second dataset. This was briefly known as
"join."

Parameters:

  - ds1 - null, or a rank n dataset with dimensions any1,a1,a2,...
  - ds2 - A rank n dataset with dimensions any2,a1,a2,...

Returns:

  - a rank n dataset with dimensions any1+any2,a1,a2, or just ds2 when
    ds1 is null.

See also: join

## Constants

PI = 3.141592653589793

E = 2.718281828459045

## contour

`public&nbsp;static&nbsp;QDataSet&nbsp;contour(QDataSet&nbsp;tds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;vv)`

contour the data in rank 2 table tds at rank 0 vv. The result is a rank
2 bundle of \[:,'x,y,z'\] where i is the contour number. The result will
have DEPEND\_0 be an monotonically increasing sequence with jumps
indicating new contours.

Parameters:

  - tds - rank 2 table
  - vv - rank 2 bundle

Returns:

## convertUnitsTo

`public&nbsp;static&nbsp;DatumRange&nbsp;&nbsp;&nbsp;convertUnitsTo(DatumRange&nbsp;dr,&nbsp;Units&nbsp;u)`  
`public&nbsp;static&nbsp;Datum&nbsp;&nbsp;&nbsp;&nbsp;convertUnitsTo(Datum&nbsp;d,&nbsp;Units&nbsp;u)`  
`public&nbsp;static&nbsp;QDataSet&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;convertUnitsTo(QDataSet&nbsp;ds,&nbsp;Units&nbsp;u)`

convert the data units to the given units, which must be convertible.

Parameters:

  - ds - datum, datum range, or dataset, e.g. '5 to 50MHz'
  - vv - the new units. e.g. 'Hz'

Returns:

  - data in the new units, e.g. '5000000 to 50000000 Hz'

## copysign

`public&nbsp;static&nbsp;QDataSet&nbsp;copysign(QDataSet&nbsp;magnitude,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;sign)`

returns a dataset with the same geometry, but having the floating-point
magnitude of the first argument with the sign of the second argument.

Parameters:

  - magnitude - dataset containing magnitude
  - sign - dataset with compatible geometry

Returns:

  - Dataset with the magnitude and sign combined.

See Also:

  - signum

## cos

`public&nbsp;static&nbsp;QDataSet&nbsp;cos(QDataSet&nbsp;ds)`

element-wise cos.

Parameters:

  - ds -

Returns:

## cosh

`public&nbsp;static&nbsp;QDataSet&nbsp;cosh(QDataSet&nbsp;ds)`

element-wise cosh.

Parameters:

  - ds -

Returns:

## createEvent

`public&nbsp;static&nbsp;QDataSet&nbsp;createEvent(java.lang.String&nbsp;timeRange,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;rgbcolor,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;annotation)`

tool for creating ad-hoc events datasets.

Parameters:

  - timeRange - a timerange string like "2010-01-01" or
    "2010-01-01/2010-01-10" or "2010-01-01 through 2010-01-09"
  - rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or
    0x0000FF (blue),
  - annotation - label for event, possibly including granny codes.

Returns:

  - a rank 2 n by 4 QDataSet with startTime, duration, rgbColor,
    annotation in each record.

## createEvent

`public&nbsp;static&nbsp;QDataSet&nbsp;createEvent(QDataSet&nbsp;append,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;timeRange,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;rgbcolor,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;annotation)`

tool for creating ad-hoc events datasets.

Parameters:

  - append - null or a dataset to append the result. This events dataset
    must have \[starttime, endtime, RBG color, string\] for each record.
  - timeRange - a timerange like "2010-01-01" or "2010-01-01/2010-01-10"
    or "2010-01-01 through 2010-01-09"
  - rgbcolor - and RGB color like 0xFF0000 (red), 0x00FF00 (green), or
    0x0000FF (blue),
  - annotation - label for event, possibly including granny codes.

Returns:

  - a rank 2 QDataSet n by 4 with startTime, duration, rgbColor,
    annotation in each record.

## dblarr

`public&nbsp;static&nbsp;QDataSet&nbsp;dblarr(int&nbsp;len0)`

create a dataset filled with zeros.

Parameters:

  - len0 -

Returns:

## dblarr

`public&nbsp;static&nbsp;QDataSet&nbsp;dblarr(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

## dblarr

`public&nbsp;static&nbsp;QDataSet&nbsp;dblarr(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

## dependsOn

`public&nbsp;static&nbsp;MutablePropertyDataSet&nbsp;dependsOn(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;dim,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;dep0)`

declare that the dataset is a dependent parameter of an independent
parameter. This isolates the QDataSet semantics, and verifies
correctness.

Parameters:

  - ds -
  - dim - dimension to declare dependence: 0,1,2.
  - dep0 -

Returns:

## detrend

`public&nbsp;static&nbsp;QDataSet&nbsp;detrend(QDataSet&nbsp;yy,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;size)`

remove D/C and low-frequency components from the data by subtracting out
the smoothed data with a boxcar of the given size. Points on the end are
zero.

Parameters:

  - yy - rank 1 dataset
  - size - size of the boxcar

Returns:

  - dataset

## dindgen

`public&nbsp;static&nbsp;QDataSet&nbsp;dindgen(int&nbsp;len0)`

returns rank 1 dataset with values \[0,1,2,...,len0-1\]

Parameters:

  - size - the number of elements

Returns:

  - rank 1 dataset with values \[0,1,2,...,len0-1\]

## dindgen

`public&nbsp;static&nbsp;QDataSet&nbsp;dindgen(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

returns rank 2 dataset with values increasing \[ \[0,1,2\], \[ 3,4,5\]
\]

Parameters:

  - len0 -
  - len1 -

Returns:

## dindgen

`public&nbsp;static&nbsp;QDataSet&nbsp;dindgen(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

returns rank 3 dataset with values increasing ( \[ \[ \[0,1,2\], \[
3,4,5\] \], \[ \[6,7,8\] \], ...\] )

Parameters:

  - len0 -
  - len1 -
  - len2 -

Returns:

  - Rank 3 dataset with elements increasing.

## diff

`public&nbsp;static&nbsp;QDataSet&nbsp;diff(QDataSet&nbsp;ds)`

return array that is the differences between each successive pair in the
dataset. Result\[i\]= ds\[i+1\]-ds\[i\], so that for an array with N
elements, an array with N-1 elements is returned. DEPEND\_0 will contain
the average of the two points.

Parameters:

  - ds - a rank 1 dataset with N elements.

Returns:

  - a rank 1 dataset with N-1 elements.

See Also:

  - accum

## dimensionCount

`public&nbsp;static&nbsp;int&nbsp;dimensionCount(QDataSet&nbsp;dss)`

returns the number of physical dimensions of a dataset. JOIN, BINS do
not increase dataset dimensionality. DEPEND increases dimensionality by
dimensionality of DEPEND ds. BUNDLE increases dimensionality by N where
N is the number of bundled datasets. Note this includes implicit
dimensions taken by the primary dataset. Z(time,freq)-\>3
rand(20,20)-\>3 B\_gsm(20,\[X,Y,Z\])-\>4

Parameters:

  - ds -

Returns:

  - the number of dimensions occupied by the data.

## div

`public&nbsp;static&nbsp;QDataSet&nbsp;div(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise div of two datasets with compatible geometry.

Parameters:

  - ds -

Returns:

## divide (/)

`public&nbsp;static&nbsp;QDataSet&nbsp;divide(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise divide of two datasets with compatible geometry.

Parameters:

  - ds -

Returns:

## eq

`public&nbsp;static&nbsp;QDataSet&nbsp;eq(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise equality test. 1.0 is returned where the two datasets are
equal. Fill is returned where either measurement is invalid.

Parameters:

  - ds -

Returns:

## equivalent

`public&nbsp;static&nbsp;boolean&nbsp;equivalent(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

returns true if and only if the dataset values are equivalent. Note this
may promote rank, etc. A rank 0 dataset is promoted to a rank 1 by
replicating the value, so for example the rank 0 "4" is equivalent to
"4,4,4".

Parameters:

  - ds1 - rank n dataset
  - ds2 - rank m dataset

Returns:

  - true if the two are equivalent.

## exp

`public&nbsp;static&nbsp;QDataSet&nbsp;exp(QDataSet&nbsp;ds)`

element-wise exponentiate e\*\*x.

Parameters:

  - ds -

Returns:

## exp10

`public&nbsp;static&nbsp;QDataSet&nbsp;exp10(QDataSet&nbsp;ds)`

element-wise exponentiate 10\*\*x.

Parameters:

  - ds -

Returns:

## expm1

`public&nbsp;static&nbsp;QDataSet&nbsp;expm1(QDataSet&nbsp;ds)`

returns ex -1. Note that for values of x near 0, the exact sum of
expm1(x) + 1 is much closer to the true result of ex than exp(x). (TODO
lost info in wiki)

Parameters:

  - ds -

Returns:

## extent

`public&nbsp;static&nbsp;QDataSet&nbsp;extent(QDataSet&nbsp;ds)`

returns a two element, rank 1 dataset containing the extent of the data.
Note this accounts for DELTA\_PLUS, DELTA\_MINUS properties. The
property QDataSet.SCALE\_TYPE is set to lin or log. The property count
is set to the number of valid measurements. TODO: this could use
MONOTONIC, but it doesn't. DELTA\_PLUS, DELTA\_MINUS make that more
difficult.

Parameters:

  - ds - rank N dataset.

Returns:

  - two element, rank 1 "bins" dataset.

See Also:

  - DataSetUtil.rangeOfMonotonic( QDataSet ds ).

## extent

`public&nbsp;static&nbsp;QDataSet&nbsp;extent(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;range)`

returns a two element, rank 1 dataset containing the extent of the data.
Note this accounts for DELTA\_PLUS, DELTA\_MINUS properties. The
property QDataSet.SCALE\_TYPE is set to lin or log. The property count
is set to the number of valid measurements. This checks the monotonic
property, and uses it to avoid iterating through the data if available.

Parameters:

  - ds -
  - range, - if non-null, return the union of this range and the extent.
    This must not contain fill\!

Returns:

  - two element, rank 1 "bins" dataset.

## fft

`public&nbsp;static&nbsp;QDataSet&nbsp;fft(QDataSet&nbsp;ds)`

Performs an FFT on the provided rank 1 dataset. A rank 2 dataset of
complex numbers is returned.

Parameters:

  - ds - a rank 1 dataset.

Returns:

  - a rank 2 dataset of complex numbers.

`public&nbsp;static&nbsp;QDataSet&nbsp;fft(QDataSet&nbsp;ds,&nbsp;QDataSet&nbsp;window,&nbsp;int&nbsp;stepFraction,&nbsp;ProgressMonitor&nbsp;mon&nbsp;)&nbsp;`

perform ffts on the waveform as we do with fftPower, but keep real and
imaginary components.

Parameters:

  - ds - the waveform rank 1,2,or 3 dataset.
  - window - the window function, like ones(1024) or windowFunction(
    FFTFilterType.Hanning, 1024 ). This is used to infer window size.
  - stepFraction - step this fraction of the window size. 1 is no
    overlap, 2 is 50% overlap, 4 is 75% overlap, etc.
  - mon - progress monitor.

Returns:

  - result\[ntime,nwindow,2\]

## fftFilter

`public&nbsp;static&nbsp;QDataSet&nbsp;fftFilter(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ops.FFTFilterType&nbsp;filt)`

## fftPower

`public&nbsp;static&nbsp;QDataSet&nbsp;fftPower(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.das2.util.monitor.ProgressMonitor&nbsp;mon)`

create a power spectrum on the dataset by breaking it up and doing ffts
on each segment. right now only rank 2 data is supported, but there is
no reason that rank 1 shouldn't be supported. Looks for
DEPEND\_1.USER\_PROPERTIES.FFT\_Translation, which should be a rank 0 or
rank 1 QDataSet. If it is rank 1, then it should correspond to the
DEPEND\_0 dimension.

Parameters:

  - ds - rank 2 dataset ds(N,M) with M\>len
  - len - the number of elements to have in each fft.
  - mon - a ProgressMonitor for the process

Returns:

  - rank 2 fft spectrum

## fftPower

`public&nbsp;static&nbsp;QDataSet&nbsp;fftPower(QDataSet&nbsp;ds)`

returns the power spectrum of the waveform. Positive frequencies are
returned for DEPEND\_0, and square of the magnitude is returned for the
values.

Parameters:

  - ds - rank 1 waveform or rank 2 array of waveforms

Returns:

## fftWindow

`public&nbsp;static&nbsp;QDataSet&nbsp;fftWindow(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len)`

perform ffts on the rank 1 dataset to make a rank2 spectrogram.

Parameters:

  - ds - rank 1 dataset
  - len - the window length

Returns:

  - rank 2 dataset.

## findex

`public&nbsp;static&nbsp;QDataSet&nbsp;findex(QDataSet&nbsp;uu,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;vv)`

returns the floating point index of each element of vv within the
monotonically increasing dataset uu. The result dataset will have the
same geometry as vv. The result will be negative when the element of vv
is below the smallest element of uu. The result will be greater than or
equal to the length of uu minus one when it is greater than all
elements.

Parameters:

  - uu - rank 1 monotonically increasing dataset.
  - vv - rank N dataset with values in the same physical dimension as
    uu.

Returns:

  - rank N dataset with the same geometry as vv.

## findgen

`public&nbsp;static&nbsp;QDataSet&nbsp;findgen(int&nbsp;len0)`

returns rank 1 dataset with values \[0,1,2,...\]

Parameters:

  - size -

Returns:

## findgen

`public&nbsp;static&nbsp;QDataSet&nbsp;findgen(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

returns rank 2 dataset with values increasing \[ \[0,1,2\], \[ 3,4,5\]
\]

Parameters:

  - len0 -
  - len1 -

Returns:

## findgen

`public&nbsp;static&nbsp;QDataSet&nbsp;findgen(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

returns rank 3 dataset with values increasing

Returns:

## floor

`public&nbsp;static&nbsp;QDataSet&nbsp;floor(QDataSet&nbsp;ds1)`

element-wise ceil function.

Parameters:

  - ds1 -

Returns:

## fltarr

`public&nbsp;static&nbsp;QDataSet&nbsp;fltarr(int&nbsp;len0)`

create a dataset filled with zeros.

Parameters:

  - len0 -

Returns:

## fltarr

`public&nbsp;static&nbsp;QDataSet&nbsp;fltarr(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

## fltarr

`public&nbsp;static&nbsp;QDataSet&nbsp;fltarr(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

## ge

`public&nbsp;static&nbsp;QDataSet&nbsp;ge(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise function returns 1 where ds1\>=ds2.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## greaterOf

`public&nbsp;static&nbsp;QDataSet&nbsp;greaterOf(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`  

element-wise function returns the greater of ds1 and ds2. If an element
of ds1 or ds2 is fill, then the result is fill.

Parameters:

  - ds1
  - ds2

Returns:

  - the bigger of the two, in the units of ds1. If an element of ds1 or
    ds2 is fill, then the result is fill.

## gt

`public&nbsp;static&nbsp;QDataSet&nbsp;gt(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise function returns 1 where ds1\>ds2.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## hanning

`public&nbsp;static&nbsp;QDataSet&nbsp;hanning(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len)`

Hanning filter for use with fftPower. ds= fftPower( hanning( randn(
20480 ), 512 ) )

## histogram

`public&nbsp;static&nbsp;QDataSet&nbsp;histogram(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;min,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;max,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;binSize)`

returns histogram of dataset, the number of points falling in each bin.

Parameters:

  - ds -
  - min -
  - max -
  - binSize -

Returns:

## histogram

`public&nbsp;static&nbsp;QDataSet&nbsp;histogram(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;binCount)`

returns a histogram of the dataset, based on the extent and scaletype of
the data. See also autoHistogram, which automatically identifies bin
width, min and max.

Parameters:

  - ds -
  - binCount - number of bins

Returns:

  - rank 1 QDataSet that is the histogram.

## interpolate

`public&nbsp;static&nbsp;QDataSet&nbsp;interpolate(QDataSet&nbsp;vv,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;findex)`

interpolate values from rank 1 dataset vv using fractional indices in
rank N findex. For example, findex=1.5 means interpolate the 1st and 2nd
indices with equal weight, 1.1 means 90% of the first mixed with 10% of
the second. No extrapolation is done, data with findex\<0 or
findex\>(vv.length()-1) are assigned the first or last value. Note there
is no check on CADENCE. Note nothing is done with DEPEND\_0, presumably
because was already calculated and used for findex.

Parameters:

  - vv - rank 1 dataset that is the data to be interpolated.
  - findex - rank N dataset of fractional indices.

Returns:

  - the result.

## interpolate

`public&nbsp;static&nbsp;QDataSet&nbsp;interpolate(QDataSet&nbsp;vv,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;findex0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;findex1)`

interpolate values from rank 2 dataset vv using fractional indices in
rank N findex, using bilinear interpolation.

Parameters:

  - vv - rank 2 dataset.
  - findex0 - rank N dataset of fractional indices for the zeroth index.
  - findex1 - rank N dataset of fractional indices for the first index.

Returns:

  - rank N dataset

## isBundle

`public&nbsp;static&nbsp;boolean&nbsp;isBundle(QDataSet&nbsp;zds)`

return true if the dataset is a bundle. It is rank 2 or rank 1, and has
the last dimension a bundle dimension.

Parameters:

  - zds -

Returns:

## isLegacyBundle

`public&nbsp;static&nbsp;boolean&nbsp;isLegacyBundle(QDataSet&nbsp;zds)`

return true if DEPEND\_1 is set and its units are EnumerationUnits. This
was the pre-bundle way of representing a bundle of datasets. It might be
supported indefinitely, because it has some nice rules about the data.
For example, data must be of the same units since there is no place to
put the property. Note the "legacy" status has been removed. This is a
fine way to easily create bundle datasets. See BUNDLE\_1 for more
information about bundle datasets.

Parameters:

  - zds -

Returns:

  - true for DEPEND\_1 where units are EnumerationUnits.

## join

`public&nbsp;static&nbsp;QDataSet&nbsp;join(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

Join two rank N datasets to make a rank N+1 dataset, with the first
dimension having two elements. This is the anti-slice operator. If the
first dataset is rank N+1 JoinDataset and the other is rank N, then the
rank N dataset is added to the rank N+1 dataset. This is
underimplemented right now, and can only join two rank N datasets or if
the first dataset is the result of a join.

Parameters:

  - ds1 - rank N dataset, or null
  - ds2 - rank N dataset

Returns:

  - rank N+1 dataset

See Also:

  - slice, concatenate

## labels

`public&nbsp;static&nbsp;QDataSet&nbsp;labels(java.lang.String[]&nbsp;labels,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;context)`

create a labels dataset for tagging rows of a dataset. If the context
has been used already, including "default", then the EnumerationUnit for
the data will be preserved. labels(\["red","green","blue"\],"default")
will always return an equivalent (and comparable) result during a
session. Example: dep1= labels( \["X","Y","Z"\], "GSM" )

Parameters:

  - labels -
  - context -

Returns:

  - rank 1 QDataSet

## labels

`public&nbsp;static&nbsp;QDataSet&nbsp;labels(java.lang.String[]&nbsp;labels)`

create a labels dataset for tagging rows of a dataset. Example: dep1=
labels( \["red","greed","blue"\] )

Parameters:

  - labels -

Returns:

  - rank 1 QDataSet

## le

`public&nbsp;static&nbsp;QDataSet&nbsp;le(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise function returns 1 where ds1\<=ds2.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## lesserOf

`public&nbsp;static&nbsp;QDataSet&nbsp;lesserOf(QDataSet&nbsp;ds1,QDataSet&nbsp;ds2)`

element-wise function returns the lesser of ds1 and ds2. If an element
of ds1 or ds2 is fill, then the result is fill.

Parameters:

  - ds1 -
  - ds2 -

Returns: the lesser of the two, in the units of ds1. If one of the two
elements is fill, then the result is fill.

## link

`public&nbsp;static&nbsp;QDataSet&nbsp;link(QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;y)`

This is like bundle, but declare the last dataset is dependent on the
first one. "link" is like a plot command where link(x,y) would behave
like plot(x,y) except you get a dataset back.

Parameters:

  - x - rank 1 dataset
  - y - rank 1 or rank 2 dataset

Returns:

## link

`public&nbsp;static&nbsp;QDataSet&nbsp;link(QDataSet&nbsp;x,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;y,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;z)`

like bundle, but declare the last dataset is dependent on the first two.

Parameters:

  - x - rank 1 dataset
  - y - rank 1 dataset
  - z - rank 1 or 2 dataset.

Returns:

## linspace

`public&nbsp;static&nbsp;QDataSet&nbsp;linspace(double&nbsp;min,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;max,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

return a rank 1 dataset with len0 linearly-spaced values, the first is
min and the last is max.

Parameters:

  - min - the first value of the series
  - max - the last value of the series.
  - len0 - the number of values

Returns:

## log

`public&nbsp;static&nbsp;QDataSet&nbsp;log(QDataSet&nbsp;ds)`

element-wise natural logarithm.

Parameters:

  - ds -

Returns:

## log10

`public&nbsp;static&nbsp;QDataSet&nbsp;log10(QDataSet&nbsp;ds)`

element-wise base 10 logarithm.

Parameters:

  - ds -

Returns:

## lt

`public&nbsp;static&nbsp;QDataSet&nbsp;lt(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise function returns 1 where ds1\<ds2.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## magnitude

`public&nbsp;static&nbsp;QDataSet&nbsp;magnitude(QDataSet&nbsp;ds)`

return the magnitudes of vectors in a rank 2 or greater dataset. The
last index must be a cartesian dimension, so it must have a depend
dataset either named "cartesian" or having the property
CARTESIAN\_FRAME. TODO: check this in the 2011 branch, I think it's
removed.

Parameters:

  - ds - of Rank N.

Returns:

  - ds of Rank N-1.

## medianFilter

`public&nbsp;static&nbsp;QDataSet&nbsp;medianFilter(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;size)`

1-D median filter with a boxcar of the given size. This is not
particularly efficient and would make a nice project for a student.
Parameters:

  - ds - rank 1 dataset. Future implementations may support higher rank
    data.
  - size - the boxcar size

Returns:

  - rank 1 dataset

## mod

`public&nbsp;static&nbsp;QDataSet&nbsp;mod(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise mod of two datasets with compatible geometry.

Parameters:

  - ds -

Returns:

## multiply (\*)

`public&nbsp;static&nbsp;QDataSet&nbsp;multiply(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise multiply of two datasets with compatible geometry.

Parameters:

  - ds -

Returns:

## ne

`public&nbsp;static&nbsp;QDataSet&nbsp;ne(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise not equal test. 1.0 is returned where elements are not
equal. Fill is returned where either measurement is invalid.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## negate (-)

`public&nbsp;static&nbsp;QDataSet&nbsp;negate(QDataSet&nbsp;ds1)`

return a dataset with each element negated.

Parameters:

  - ds1 -

Returns:

## not

`public&nbsp;static&nbsp;QDataSet&nbsp;not(QDataSet&nbsp;ds1)`

element-wise logical not function. non-zero is true, zero is false.

`TODO:&nbsp;This&nbsp;isn't&nbsp;working,&nbsp;use&nbsp;(&nbsp;ds1.eq(1)&nbsp;)&nbsp;instead.`

Parameters:

  - ds1 -
  - ds2 -

Returns:

## ones

`public&nbsp;static&nbsp;QDataSet&nbsp;ones(int&nbsp;len0)`

return new dataset filled with ones.

Parameters:

  - len0 -

Returns:

## ones

`public&nbsp;static&nbsp;QDataSet&nbsp;ones(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

return new dataset filled with ones.

Parameters:

  - len0 -

Returns:

## ones

`public&nbsp;static&nbsp;QDataSet&nbsp;ones(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

return new dataset filled with ones.

Parameters:

  - len0 -

Returns:

## or

`public&nbsp;static&nbsp;QDataSet&nbsp;or(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

element-wise logical or function. returns 1 where ds1 is non-zero or ds2
is non-zero.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## outerProduct

`public&nbsp;static&nbsp;QDataSet&nbsp;outerProduct(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

returns outerProduct of two rank 1 datasets, a rank 2 dataset with
elements R\[i,j\]= ds1\[i\] \* ds2\[j\].

Parameters:

  - ds1 - Rank 1 dataset having length M
  - ds2 - Rank 1 dataset having length N

Returns:

  - Rank 2 dataset lengths M,N

## pow (\*\*)

`public&nbsp;static&nbsp;QDataSet&nbsp;pow(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;pow)`

element-wise pow (\*\* in FORTRAN, ^ in IDL) of two datasets with the
same geometry.

Parameters:

  - ds1 -
  - pow - dataset or scalar

Returns:

## rand

`public&nbsp;static&nbsp;QDataSet&nbsp;rand(int&nbsp;len0)`

return returns a rank 1 dataset of random uniform numbers from \[0,1\].

## randn

`public&nbsp;static&nbsp;QDataSet&nbsp;randn(int&nbsp;len0)`

return returns a rank 1 dataset of random numbers of a guassian (normal)
distribution.

## randomn

`public&nbsp;static&nbsp;QDataSet&nbsp;randomn(long&nbsp;seed,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

returns a rank 1 dataset of random numbers of a guassian (normal)
distribution. System.currentTimeMillis() may be used for the seed.

Parameters:

  - seed -
  - len0 -

Returns:

## randomu

`public&nbsp;static&nbsp;QDataSet&nbsp;randomu(long&nbsp;seed,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

returns a rank 1 dataset of random numbers of a uniform distribution.
System.currentTimeMillis() may be used for the seed.

Parameters:

  - seed -
  - len0 -

Returns:

## rebin

`public&nbsp;static&nbsp;DDataSet&nbsp;rebin(QDataSet&nbsp;ds,&nbsp;QDataSet&nbsp;newTags0,&nbsp;QDataSet&nbsp;newTags1)&nbsp;`

returns a dataset with tags specified by newTags

  - ds a rank 2 dataset. This can be a bundle dataset of \[i;X,Y,Z\]
  - newTags0 rank 1 monotonic dataset
  - newTags1 rank 1 monotonic dataset

Returns:

  - rank 2 dataset with newTags0 for the DEPEND\_0 tags, newTags1 for
    the DEPEND\_1 tags.

## rebinBundle

`public&nbsp;static&nbsp;DDataSet&nbsp;rebinBundle(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;dep0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;dep1)`

takes rank 2 bundle (x,y,z) and averages it into table z(x,y). This is
similar to what happens in the spectrogram routine.

Parameters:

  - ds - rank 2 bundle(x,y,z)
  - dep0 - the depend0 for the result
  - dep1 - the depend1 for the result

Returns:

  - rank 2 dataset of z averages with depend\_0 and depend\_1.

## reduceMax

`public&nbsp;static&nbsp;QDataSet&nbsp;reduceMax(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;dim)`

reduce the dataset's rank by reporting the max of all the elements along
a dimension. Only QUBEs are supported presently.

Parameters:

  - ds - rank N qube dataset.
  - dim - zero-based index number.

Returns:

## reduceMean

`public&nbsp;static&nbsp;QDataSet&nbsp;reduceMean(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;dim)`

reduce the dataset's rank by reporting the mean of all the elements
along a dimension. Only QUBEs are supported presently.

Parameters:

  - ds - rank N qube dataset.
  - dim - zero-based index number.

Returns:

## reduceMin

`public&nbsp;static&nbsp;QDataSet&nbsp;reduceMin(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;dim)`

reduce the dataset's rank by reporting the min of all the elements along
a dimension. Only QUBEs are supported presently.

Parameters:

  - ds - rank N qube dataset.
  - dim - zero-based index number.

Returns:

## reform

`public&nbsp;static&nbsp;QDataSet&nbsp;reform(QDataSet&nbsp;ds)`

Reshape the dataset to remove the first dimension with length 1,
reducing its rank by 1. Dependencies are also preserved.

Parameters:

  - ds - a rank r dataset \[1,m\], \[1,n,m\], etc.

Returns:

  - a rank r-1 dataset \[m\], \[n,m\], etc.

## reform

`public&nbsp;static&nbsp;QDataSet&nbsp;reform(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int[]&nbsp;qube)`

change the dimensionality of the elements of the QUBE dataset. For
example, convert \[1,2,3,4,5,6\] to \[\[1,2\],\[3,4\],\[5,6\]\].

params:

  - ds
  - qube the dimensions of the result dataset.

returns:

  - a new dataset with the specified dimensions, and the properties
    (e.g. UNITS) of the input dataset.

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(double&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

returns rank 1 dataset with value

Parameters:

  - val - fill the dataset with this value.
  - len0 -

Returns:

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(double&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

returns rank 2 dataset filled with value

Parameters:

  - val - fill the dataset with this value.
  - len0 -
  - len1 -

Returns:

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(double&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

returns rank 3 dataset with filled with value.

Parameters:

  - val - fill the dataset with this value.
  - len0 -
  - len1 -
  - len2 -

Returns:

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(float&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

returns rank 1 dataset with value

Parameters:

  - val - fill the dataset with this value.
  - len0 -

Returns:

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(float&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

returns rank 2 dataset filled with value

Parameters:

  - val - fill the dataset with this value.
  - len0 -
  - len1 -

Returns:

## replicate

`public&nbsp;static&nbsp;WritableDataSet&nbsp;replicate(float&nbsp;val,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

returns rank 3 dataset with filled with value.

Parameters:

  - val - fill the dataset with this value.
  - len0 -
  - len1 -
  - len2 -

Returns:

## rescaleRange

`public&nbsp;static&nbsp;QDataSet&nbsp;rescaleRange(QDataSet&nbsp;dr,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;min,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;max)`

returns rank 1 QDataSet range relative to the range in "dr", where 0. is
the minimum, and 1. is the maximum. For example rescaleRange(ds,1,2) is
scanNext, rescaleRange(ds,-1,0) is scanPrevious,
rescaleRange(ds,-0.5,1.5) is zoomOut.

Parameters:

  - dr - a QDataSet with "min,max" for BINS\_0 and with nonzero width.
  - min - the new min normalized with respect to this range. 0. is this
    range's min, 1 is this range's max, 0 is min-width.
  - max - the new max width normalized with respect to this range. 0. is
    this range's min, 1 is this range's max, 0 is min-width.

Returns:

  - new rank 1 QDataSet range.

## residuals

`public&nbsp;static&nbsp;QDataSet&nbsp;residuals(QDataSet&nbsp;ds,&nbsp;int&nbsp;boxcarSize)&nbsp;`

returns number of stddev from adjacent data.

  - ds, rank 1 dataset.
  - boxcarSize

Returns:

  - QDataSet

## reverse

`public&nbsp;static&nbsp;QDataSet&nbsp;reverse(QDataSet&nbsp;ds)`

returns the reverse of the rank 1 dataset.

Parameters:

  - ds -

Returns:

## ripples

`public&nbsp;static&nbsp;QDataSet&nbsp;ripples(&nbsp;int&nbsp;len0&nbsp;)`

rank 1 dataset for demos. It contains fill at index 13.

Parameters:

  - len0 - size of the first dimension

Returns:

`public&nbsp;static&nbsp;QDataSet&nbsp;ripples(&nbsp;int&nbsp;len0,&nbsp;int&nbsp;len1&nbsp;)`

rank 2 dataset for demos.

Parameters:

  - len0 - size of the first dimension
  - len1 - size of the second dimension

Returns:

`public&nbsp;static&nbsp;QDataSet&nbsp;ripples(&nbsp;int&nbsp;len0,&nbsp;int&nbsp;len1,&nbsp;int&nbsp;len2&nbsp;)`

rank 3 dataset for demos.

Parameters:

  - len0 - size of the first dimension
  - len1 - size of the second dimension
  - len2 - size of the third dimension

Returns:

`public&nbsp;static&nbsp;QDataSet&nbsp;ripples(&nbsp;int&nbsp;len0,&nbsp;int&nbsp;len1,&nbsp;int&nbsp;len2,&nbsp;int&nbsp;len3&nbsp;)`

rank 4 dataset for demos.

Parameters:

  - len0 - size of the first dimension
  - len1 - size of the second dimension
  - len2 - size of the third dimension
  - len3 - size of the fourth dimension

Returns:

## ripplesSpectrogramTimeSeries

return fake position data for testing result is rank 2 bundle \[len,27\]

Parameters:

  - len -

Returns:

## ripplesTimeSeries

`public&nbsp;static&nbsp;QDataSet&nbsp;ripplesTimeSeries(int&nbsp;len)`

return fake rank 1 data timeseries for testing

Parameters:

  - len - the number of records

Returns:

  - rank 1 time series. (like density(time))

## ripplesWaveformTimeSeries

return fake waveform data for testing result is rank 2 bundle
\[len,512\]

Parameters:

  - len - number of 512-element waveforms.

Returns:

  - rank 2 dataset with record for the zeroth dimension and offset for
    the second.

## safeName

`public&nbsp;static&nbsp;java.lang.String&nbsp;safeName(java.lang.String&nbsp;suggest)`

Make a Java-style identifier from the provided string, which will only
include a-z, A-Z, 0-9 (though not the first), and \_. For example,
"a\>b" becomes agtb.

Parameters:

  - suggest - A string suggesting a name. The non-compliant characters
    are replaced. for example

Returns:

  - a string guarenteed to be useful as an identifier.

## sawtooth

`public&nbsp;static&nbsp;QDataSet&nbsp;sawtooth(QDataSet&nbsp;t)`

generates a sawtooth from the tags, where a peak occurs with a period
2\*PI. All values of T should be ge zero. TODO: I think there should be
a modp function that is always positive. (-93 % 10 -\>7 though...)

Parameters:

  - t - time

Returns:

  - /|/|/|

## shuffle

`public&nbsp;static&nbsp;QDataSet&nbsp;shuffle(QDataSet&nbsp;ds)`

returns a rank 1 dataset of indices that shuffle the rank 1 dataset ds

`s=&nbsp;shuffle(&nbsp;ds&nbsp;)`  
`dsShuffled=&nbsp;ds[s]`  
`&nbsp;&nbsp;&nbsp;&nbsp;`

Parameters:

  - ds - rank 1 dataset

Returns:

  - rank 1 dataset of integer indices.

## signum

`public&nbsp;static&nbsp;QDataSet&nbsp;signum(QDataSet&nbsp;ds1)`

returns the signum function of the argument; 0.0 if the argument is
zero, 1.0 if the argument is greater than zero, -1.0 if the argument is
less than zero.

Parameters:

  - ds1 -

Returns:

  - \-1.0, 0.0, or 1.0 to indicate the sign.

See Also:

  - copysign

## sin

`public&nbsp;static&nbsp;QDataSet&nbsp;sin(QDataSet&nbsp;ds)`

element-wise sin.

Parameters:

  - ds -

Returns:

## sinh

`public&nbsp;static&nbsp;QDataSet&nbsp;sinh(QDataSet&nbsp;ds)`

element-wise sinh.

Parameters:

  - ds -

Returns:

## smooth

`public&nbsp;static&nbsp;QDataSet&nbsp;smooth(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;size)`

run boxcar average over the dataset, returning a dataset of same
geometry. Points near the edge are simply copied from the source
dataset. The result dataset contains a property "weights" that is the
weights for each point.

Parameters:

  - ds - a rank 1 dataset of size N
  - size - the number of adjacent bins to average

Returns:

  - rank 1 dataset of size N

## smoothFit

`public&nbsp;static&nbsp;QDataSet&nbsp;smoothFit(QDataSet&nbsp;xx,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;yy,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;size)`

run boxcar average over the dataset, returning a dataset of same
geometry. Points near the edge are fit to a line and replaced. The
result dataset contains a property "weights" that is the weights for
each point.

Parameters:

  - xx - a rank 1 dataset of size N
  - yy - a rank 1 dataset of size N
  - size - the number of adjacent bins to average. If size is greater
    than yy.length, size is reset to yy.length.

Returns:

  - rank 1 dataset of size N

## sort

`public&nbsp;static&nbsp;QDataSet&nbsp;sort(QDataSet&nbsp;ds)`

returns a rank 1 dataset of indices that sort the rank 1 dataset ds.
This is not the dataset sorted. For example:

`ds=&nbsp;randn(2000)`  
`s=&nbsp;sort(&nbsp;ds&nbsp;)`  
`dsSorted=&nbsp;ds[s]`  
`&nbsp;&nbsp;&nbsp;&nbsp;`

Parameters:

  - ds - rank 1 dataset

Returns:

  - rank 1 dataset of indices that sort the input dataset.

## sqrt

`public&nbsp;static&nbsp;QDataSet&nbsp;sqrt(QDataSet&nbsp;ds)`

element-wise sqrt.

Parameters:

  - ds -

Returns:

## square

`public&nbsp;static&nbsp;QDataSet&nbsp;square(QDataSet&nbsp;t)`

generates a square from the tags, where a the signal is 1 from 0-PI, 0
from PI-2\*PI, etc.

Parameters:

  - t - time

Returns:

  - square wave with a period of 2 PI.

## subtract (-)

`public&nbsp;static&nbsp;QDataSet&nbsp;subtract(QDataSet&nbsp;ds1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds2)`

subtract one dataset from another.

Parameters:

  - ds1 -
  - ds2 -

Returns:

## taggen

`public&nbsp;static&nbsp;MutablePropertyDataSet&nbsp;taggen(double&nbsp;base,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;dcadence,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;org.das2.datum.Units&nbsp;units)`

creates tags. First tag will be start and they will increase by cadence.
Units specifies the units of each tag.

Parameters:

  - start -
  - cadence -
  - len0 -
  - units -

Returns:

## tan

`public&nbsp;static&nbsp;QDataSet&nbsp;tan(QDataSet&nbsp;ds)`

element-wise tan.

Parameters:

  - ds -

Returns:

## tanh

`public&nbsp;static&nbsp;QDataSet&nbsp;tanh(QDataSet&nbsp;ds)`

element-wise tanh.

Parameters:

  - ds -

Returns:

## timegen

`public&nbsp;static&nbsp;QDataSet&nbsp;timegen(java.lang.String&nbsp;baseTime,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java.lang.String&nbsp;cadence,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len0)`

returns rank 1 dataset with values \[0,1,2,...\]

Parameters:

  - baseTime - e.g. "2003-02-04T00:00"
  - cadence - e.g. "4.3 sec" "1 day"
  - len0 - the number of elements.

Returns:

  - rank 1 dataset

## toDegrees

`public&nbsp;static&nbsp;QDataSet&nbsp;toDegrees(QDataSet&nbsp;ds)`

## toRadians

`public&nbsp;static&nbsp;QDataSet&nbsp;toRadians(QDataSet&nbsp;ds)`

## toTimeDataSet

`public&nbsp;static&nbsp;QDataSet&nbsp;toTimeDataSet(&nbsp;QDataSet&nbsp;years,&nbsp;QDataSet&nbsp;mons,&nbsp;QDataSet&nbsp;days,&nbsp;QDataSet&nbsp;hour,&nbsp;QDataSet&nbsp;minute,&nbsp;QDataSet&nbsp;second,&nbsp;QDataSet&nbsp;nano&nbsp;)`

returns a rank 1 dataset of timetags, by adding the components. Any of
the components can be null, except for years and days.

Parameters:

  - years - the years. (2010) Less than 100 is interpreted as 19xx.
  - mons - the months (1..12), or null. If null, then days are day of
    year
  - days - the day of month (1..28) or day of year.
  - hour - null or the hours of the day.
  - minute - null or the minutes of the day
  - second - null or the seconds of the day
  - nano - null or the nanoseconds (1e-9) of the day

Returns:

  - a rank 1 dataset with Units.us2000 (non-leap microseconds since
    2000-01-01T00:00). Be sure to check the units as a future version
    may change.

## total

`public&nbsp;static&nbsp;double&nbsp;total(QDataSet&nbsp;ds)`

return the total of all the elements in the dataset, returning a rank 0
dataset. If there are invalid measurements, then fill is returned. Does
not support BINS or BUNDLE dimensions.

Parameters:

  - ds -

Returns:

  - the unweighted total of the dataset, or -1e31 if fill was
    encountered.

## total

`public&nbsp;static&nbsp;QDataSet&nbsp;total(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;dim)`

reduce the dataset's rank by totalling all the elements along a
dimension. Only QUBEs are supported presently.

Parameters:

  - ds - rank N qube dataset. N=1,2,3,4
  - dim - zero-based index number.

Returns:

## transpose

`public&nbsp;static&nbsp;QDataSet&nbsp;transpose(QDataSet&nbsp;ds)`

Transpose the rank 2 dataset.

## uniqValues

`public&nbsp;static&nbsp;QDataSet&nbsp;uniqValues(QDataSet&nbsp;ds,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;sort)`

return the unique elements from the dataset. If sort is null (jython
None), then the dataset is assumed to be monotonic, and only repeating
values are coalesced. If sort is non-null, then it is the result of the
function "sort" and should be a rank 1 list of indices that sort the
data. renamed uniqValues from uniq to avoid confusion with the IDL
command.

Parameters:

  - ds -
  - sort -

Returns:

## valid

`public&nbsp;static&nbsp;QDataSet&nbsp;valid(QDataSet&nbsp;ds)`

returns a dataset with zero where the data is invalid, and positive
non-zero where the data is valid. (This just returns the weights plane
of the dataset.) r= where( valid( ds ) )

Parameters:

  - ds - a rank N dataset that might have FILL\_VALUE, VALID\_MIN or
    VALID\_MAX set.

Returns:

  - a rank N dataset with the same geometry, with zeros where the data
    is invalid and \>0 where the data is valid.

## where

`public&nbsp;static&nbsp;QDataSet&nbsp;where(QDataSet&nbsp;ds)`

returns a dataset containing the indices of where the dataset is
non-zero. For a rank 1 dataset, returns a rank 1 dataset with indices
for the values. For a higher rank dataset, returns a rank 2 qube dataset
with ds.rank() elements in the first dimension. Note when the dataset is
all zeros (false), the result is a zero-length array, as opposed to IDL
which would return a -1 scalar.

Parameters:

  - ds - of any rank M greater than 0.

Returns:

  - when ds is rank 1, a rank 1 list of N indices. When ds is rank M\>1,
    rank 2 dataset with N by M elements, where N is the number of
    non-zero elements found.

## zeros

`public&nbsp;static&nbsp;WritableDataSet&nbsp;zeros(int&nbsp;len0)`

return new dataset filled with zeros. Note, unlike Matlab which would
return a rank 2 matrix of data, this returns a rank 1 dataset.

Parameters:

  - len0 - the number of elements

Returns:

  - an Qube dataset with this dimension.

## zeros

`public&nbsp;static&nbsp;WritableDataSet&nbsp;zeros(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1)`

return new dataset filled with zeros.

Parameters:

  - len0 -

Returns:

## zeros

`public&nbsp;static&nbsp;WritableDataSet&nbsp;zeros(int&nbsp;len0,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len1,`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;len2)`

return new dataset filled with zeros.

Parameters:

  - len0 -

Returns:

## zeros

`public&nbsp;static&nbsp;WritableDataSet&nbsp;zeros(QDataSet&nbsp;ds)`

return a new dataset filled with zeroes that has the same geometry as
the given dataset. Only supports QUBE datasets.

Parameters:

  - ds -

Returns:

  - a new dataset with filled with zeroes with the same geometry.

# Misc

## getParam

`getParam(&nbsp;name,&nbsp;default&nbsp;[,&nbsp;label[,&nbsp;values&nbsp;]]&nbsp;&nbsp;)`

returns the parameter with the name, or the default if not provided.
This is an interesting operator because it is defined in each context,
and parameters are passed in differently in each case.

Params:

  - name - the unique name of the parameter, which must be valid a Java
    identifier.
  - default - a default value for the parameter.
  - label - a short label describing the use. (This should probably be
    renamed "title" since a sentence is okay.)
  - values - is a list of values enumerating the possible values for
    this argument. Note Autoplot doesn't check that these are valid, but
    automatic GUIs limit the option.

How are these typed? "foo" is a string, 4.0 is a double, etc. TODO: need
documentation on interpretation.

For python data sources,
vap+jyds:<script_file>?<paramName>=<paramValue>. Use of this function
will result in an item in the datasource editor.

For --script on the command line, it's a command line argument.

For application context scripts, the default value is always used, but a
future rev may create a GUI. There's an experimental mode for this.
Holding shift and pressing the execute will enter a GUI.

## downloadResourceAsTempFile

`downloadResourceAsTempFile(&nbsp;url,&nbsp;mon&nbsp;)&nbsp;-&gt;&nbsp;File`  
`downloadResourceAsTempFile(&nbsp;url,&nbsp;timeoutSeconds,&nbsp;mon&nbsp;)&nbsp;-&gt;&nbsp;File`

Download the resource into a file. The URL may be any web address, and
may contain parameters (unlike the FileSystem). Note, the downloaded
resource may be reused by other threads for 10 seconds. This allows
scripts to be simpler and more abstract, written to load one variable
but actually able to load many efficiently.

Params:

  - url - Url to download
  - timeoutSeconds - integer number of seconds to allow use of cached
    file. The default is 10 seconds. 12 hours or 43200 seconds is the
    limit. 0 is allowed.
  - mon - ProgressMonitor to monitor the download.

Returns:

  - File containing the data, which will be deleted when the application
    exits. (TODO: server apps?)

Throws:

  - java.lang.IOException when there is a problem downloading the file

Example:

`fil=&nbsp;downloadResourceAsTempFile(&nbsp;URL('`&lt;http://autoplot.org/data/autoplot.dat&gt;`'),&nbsp;monitor&nbsp;)`

## getFile( surl, mon )

`getFile(&nbsp;surl,&nbsp;mon&nbsp;)`

Download the file and make it available to the script. The URL may not
contain parameters, but the result is cached.

Params:

  - url - Url to download, without ? and params
  - mon - ProgressMonitor to monitor the download.

Returns:

  - File containing the data, which will persist in the user's cache.

## getDataSet

`getDataSet(&nbsp;uri&nbsp;)`

returns a QDataSet for the given URI. Execution will stop at this point
until the dataset is loaded.

`getDataSet(&nbsp;uri,&nbsp;monitor&nbsp;)`

can be used to monitor the download. Note "monitor" is the local
variable that contains a ProgressMonitor object.

`uri=&nbsp;'`&lt;http://www.rbsp-ect.lanl.gov/data_pub/rbspa/hope/level2/rbspa_rel01_ect-hope-sci-L2_$Y$m$d_v$(v,sep&gt;`).cdf?FEDU'`  
`timerange=&nbsp;getParam(&nbsp;'timerange',&nbsp;'2013-04-25',&nbsp;'timerange&nbsp;to&nbsp;load'&nbsp;)`  
`ds=&nbsp;getDataSet(&nbsp;uri,&nbsp;timerange&nbsp;)`

When the uri can load data from any timerange, as with aggregations,
then this will load the data for the given timerange, expressed as
string.

## listDirectory

`listDirectory(&nbsp;uri&nbsp;)`

For example:

`files=&nbsp;listDirectory(&nbsp;'`&lt;http://autoplot.org/data/&gt;`*.cdf'&nbsp;)`

returns a listing of the directory "uri." If uri ends with a slash, then
the directory is listed without filtering, otherwise the part following
the slash is a glob that is matched. Note, the list does not contain the
folder name, so it is typically added to the result:

`files=&nbsp;listDirectory(&nbsp;'`&lt;http://autoplot.org/data/&gt;`*.cdf'&nbsp;)`  
`for&nbsp;f&nbsp;in&nbsp;files:`  
`&nbsp;&nbsp;&nbsp;print&nbsp;'`&lt;http://autoplot.org/data/'+f&gt;

## Color

java.awt.Color is imported, so for example Color.RED may be used.

`dom.plotElements[0].style.color=&nbsp;Color.RED`

## DataSetBuilder

The DataSetBuilder object is useful for creating datasets.

`from&nbsp;org.virbo.dsutil&nbsp;import&nbsp;DataSetBuilder`  
`dsb=&nbsp;DataSetBuilder(1,100)&nbsp;&nbsp;#&nbsp;creates&nbsp;a&nbsp;rank&nbsp;1&nbsp;with&nbsp;100&nbsp;records&nbsp;pre-allocated.&nbsp;`  
`for&nbsp;i&nbsp;in&nbsp;xrange(115):`  
`&nbsp;&nbsp;dsb.putValue(-1,0.0)&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;-1&nbsp;means&nbsp;use&nbsp;the&nbsp;built&nbsp;in&nbsp;position`  
`&nbsp;&nbsp;dsb.nextRecord()`  
`plot(dsb.getDataSet())`

`from&nbsp;org.virbo.dsutil&nbsp;import&nbsp;DataSetBuilder`  
`dsb=&nbsp;DataSetBuilder(2,100,10)&nbsp;&nbsp;#&nbsp;creates&nbsp;a&nbsp;rank&nbsp;2&nbsp;with&nbsp;100&nbsp;10-element&nbsp;records&nbsp;pre-allocated.&nbsp;`  
`for&nbsp;i&nbsp;in&nbsp;range(115):`  
`&nbsp;&nbsp;for&nbsp;j&nbsp;in&nbsp;range(10):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dsb.putValue(i,j,0.0)&nbsp;&nbsp;`  
`plot(dsb.getDataSet())`

## putProperty

The putProperty method sets the property on a dataset. For datasets that
can be modified (mutable), this sets the property and the dataset is
returned. For datasets that are immutable, a copy is made the property
is set on the copy.

`ds=&nbsp;ripples(20)`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.UNITS,&nbsp;Units.eV&nbsp;)`

## dataset

Converts many objects into QDataSet. For example dataset(\[1,2,3\])
converts the Python array into a 3-element QDataSet.

## datum

Converts many objects into Datum. For example datum(1) into the
dimensionless Datum "1", and datum('2014-05-06T07:08'). Note
Units.days.createDatum(20) can be used to create datums as well.

## LinFit

LinFit is a code that does linear fits of Y(X) where there may be errors
in Y. For example:

`x=&nbsp;linspace(&nbsp;0,10,200&nbsp;)`  
`y=&nbsp;x&nbsp;*&nbsp;6.4&nbsp;+&nbsp;0.4&nbsp;+&nbsp;randn(200)&nbsp;`  
`from&nbsp;org.virbo.dsutil&nbsp;import&nbsp;LinFit`  
`lf=&nbsp;LinFit(x,y)`  
`setLayoutOverplot(2)`  
`plot(&nbsp;0,&nbsp;x,y&nbsp;)`  
`plotx(&nbsp;1,&nbsp;x,&nbsp;lf.getB()&nbsp;*&nbsp;x&nbsp;+&nbsp;lf.getA(),&nbsp;color=Color.RED&nbsp;)`

# Slice and Trim in Python

The slice and trim operators are available in Python as index operators.
For example:

`ds=&nbsp;ripples(20,30)`  
`s1=&nbsp;ds[10,:]`

The trim operator is similar:

`ds=&nbsp;ripples(20,30)`  
`t1=&nbsp;ds[5:15,:]`

## Other useful Java stuff

`java.lang.System.currentTimeMillis()`  
`Runtime.getRuntime().maxMemory()&nbsp;&nbsp;&nbsp;memory&nbsp;available&nbsp;to&nbsp;the&nbsp;JVM`  
`Runtime.getRuntime().totalMemory()&nbsp;memory&nbsp;allocated&nbsp;by&nbsp;the&nbsp;JVM&nbsp;`  
`Runtime.getRuntime().freeMemory()&nbsp;&nbsp;free&nbsp;memory&nbsp;of&nbsp;total&nbsp;memory.`

# DOM

The DOM represents the state of the application, including the canvas,
the plots, the plot elements on each plot, and all the data sources. For
example,

`dom.timeRange=&nbsp;DatumRangeUtil.parseTimeRange('2014')`  
`print&nbsp;dom.bindings`

# Proper, Fully-Capable, Jython Scripts

Ed W at RPWG points out that python provides some of the functionality I
recreate, if scientists were willing to learn a little python. Also Bob
W and I were discussing a method for defining DataSourceEditorPanels for
jyds sources. I've always meant to have an alternate form for specifying
these scripts and this section begins this discussion.

`def&nbsp;mysource(&nbsp;orbit='A'&nbsp;):`  
`&nbsp;&nbsp;&quot;&quot;&quot;Look&nbsp;up&nbsp;data&nbsp;for&nbsp;an&nbsp;orbit.`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orbit:&nbsp;the&nbsp;orbit&nbsp;number&nbsp;to&nbsp;lookup.&nbsp;A,B,C,0-41&quot;&quot;&quot;`

`class&nbsp;plugin:`  
`&nbsp;&nbsp;def&nbsp;dataSourceEditorPanel(&nbsp;uri&nbsp;):&nbsp;uri`  
`&nbsp;&nbsp;def&nbsp;getDataSet(&nbsp;params&nbsp;):&nbsp;QDataSet,&nbsp;or&nbsp;dictionary&nbsp;of&nbsp;calculated&nbsp;parameters`  
`&nbsp;&nbsp;def&nbsp;formatDataSet(&nbsp;QDataSet,&nbsp;params&nbsp;)`

# TimeSeriesBrowse

Time Series Browse is the datasource's capability to cover long
timeseries. For example a script shows the outside temperature, and
users can use the script to look at the temperature of any day.

This can be done in two ways. First, you can write a script that takes
one file and produces a dataset. When script uses the variable
"resourceURI" to point to the file, this variable can be an aggregation
and Autoplot's aggregation feature can use the script to read in each
day's data.

Second, the script itself can handle the time range as a parameter. Here
the parameter "timerange" is a string that defines the time range
requested by the user. It is a string that is parsed with the routine
DatumRangeUtil.parseTimeRange which returns a DatumRange representing
the range. Examples show how this is used.

If either resourceURI is an aggregation or the timerange parameter is
used by the script, Autoplot will listen to the axes and re-request data
as we navigate to other time ranges. Note the time series browse
capability also supports a resolution, but this is currently not used in
scripts. They will always load the data at the native resolution. The
script can report a resolution, however, using the CACHE\_TAG property
in the result. For example, a script tries to load low resolution data
if available, and then falls back to high resolution when it is not and
reduces the result. Here the CACHE\_TAG property must be set for the
DEPEND\_0 timetags of the result.
<http://autoplot.org/data/jyds/eg/tsbRes.jyds>

# Listening to Events

GUI events are handled nicely in Jython, often making it so just a
little code is needed to handle events. For example,
org.das2.components.DataPointRecorder will fire off events as new points
are added. In Java, this requires a bit of boilerplate code to listen to
the events, but in Jython the code is simple:

`dpr=&nbsp;org.das2.components.DataPointRecorder()`  
`def&nbsp;mydataSetUpdated(event):`  
`&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;event&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`dpr.dataSetUpdated=&nbsp;mydataSetUpdated`

Here dpr has the Java Bean pattern addDataSetUpdateListener which has
the single method dataSetUpdated.

Here's a Box Selector:

`from&nbsp;org.das2.event&nbsp;import&nbsp;BoxSelectorMouseModule`  
`mm=&nbsp;BoxSelectorMouseModule.create(&nbsp;dom.plots[0].controller.dasPlot,&nbsp;'demo&nbsp;box'&nbsp;)`  
`def&nbsp;boxSelected(event):`  
`&nbsp;&nbsp;&nbsp;print&nbsp;event`  
`mm.boxSelected=&nbsp;boxSelected`  
`dom.plots[0].controller.dasPlot.addMouseModule(mm)`

Here's a slicer:

`mm=&nbsp;DataPointSelectorMouseModule(&nbsp;plot,&nbsp;None,&nbsp;'demo&nbsp;slice',&nbsp;VerticalSliceSelectionRenderer(&nbsp;plot&nbsp;)&nbsp;)`  
`def&nbsp;mousePointSelected(event):`  
`&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;event`  
`mm.dataPointSelected=&nbsp;mousePointSelected`

## Reading the stack trace on error messages

It's tricky to decipher the stack traces in error messages when there's
a problem in the call back, because Autoplot is not built to receive and
interpret these messages. In the stack trace, look for the name of the
script (demoSlice2.jy in this case):

`at&nbsp;org.python.core.Py.AttributeError(Py.java:127)`  
`at&nbsp;org.python.core.PyObject.noAttributeError(PyObject.java:991)`  
`at&nbsp;org.python.core.PyObject.__getattr__(PyObject.java:986)`  
`at&nbsp;org.python.pycode._pyx423.mousePointSelected$1(demoSlice2.jy:27)&nbsp;&nbsp;&nbsp;&lt;---HERE`  
`at&nbsp;org.python.pycode._pyx423.call_function(demoSlice2.jy)`  
`at&nbsp;org.python.core.PyTableCode.call(PyTableCode.java:217)`  
`at&nbsp;org.python.core.PyTableCode.call(PyTableCode.java:437)`  
`at&nbsp;org.python.core.PyFunction.__call__(PyFunction.java:189)`  
`at&nbsp;org.python.core.PyCompoundCallable.__call__(PyCompoundCallable.java:28)`  
`at&nbsp;org.python.core.PyObject.__call__(PyObject.java:460)`  
`at&nbsp;org.python.core.PyObject._jcallexc(PyObject.java:2838)`  
`at&nbsp;org.python.core.PyObject._jcall(PyObject.java:2870)`  
`at&nbsp;org.python.proxies.org.das2.event.DataPointSelectionListener$Adapter.dataPointSelected(Unknown&nbsp;Source)`  
`at&nbsp;org.das2.event.DataPointSelectorMouseModule.fireDataPointSelectionListenerDataPointSelected(DataPointSelectorMouseModule.java:124)`  
`...`

# DataSets are immutable, sort of

The QDataSet interface is immutable, or read-only, and should be treated
so. Most QDataSet implementations have a mutable version of the
interface, however, which is so implementations can be efficient. The
idea here is that the guy making the dataset knows that it is mutable
and can build it up, then hand it off to the calling code who knows only
that it is a QDataSet and immutable.

Unfortunately, Jython is loosely typed, and a number of scripts use the
fact that the dataset is mutable in their implementation. This can
result in problems, when datasets are cached and mutating the dataset
means mutating it for everybody. The bug motivating this section was
caused when a script was slicing the rank 2 y tags and putting them back
in the data, and then crashing when rerun because the y tags had already
been sliced.

For example in Jython, you can do this:

`ds=&nbsp;findgen(20)`  
`ds[3]=&nbsp;float('NaN')`  
`plot(&nbsp;ds&nbsp;)`

But what if the findgen command were optimized so successive calls would
return the same dataset object? Essentially they would be failing their
contract.

Update Jan 2014: Data set implementations that allow for mutability via
putProperty or putValue now have a makeImmutable() method that will
result in runtime errors if these methods are called again. Because if
this, clients should call isImmutable and make a copy if they need to
modify a dataset.

# Other Commands

A few other things are imported into sessions automatically, because
they are useful and we don't want to burden new users with having to
import them.

  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/qds/ops/Ops.html#method_summary>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/autoplot/jythonsupport/JythonOps.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/autoplot/jythonsupport/Util.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/qds/QDataSet.html>
    (prefix with class name: QDataSet.DEPEND\_0, etc)
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/qds/util/BinAverage.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/qds/util/Reduction.html>

These are prefixed with the class name (e.g. Units.cm):

  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/datum/DatumRange.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/datum/Units.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/datum/DatumRangeUtil.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/datum/TimeUtil.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/datum/TimeParser.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/util/filesystem/FileSystem.html>
  - <https://ci-pw.physics.uiowa.edu/job/autoplot-javadoc/lastSuccessfulBuild/artifact/doc/org/das2/fsm/FileStorageModel.html>

These are useful but must be imported:

  - from org.das2.qds import DataSetUtil
    <http://apps-pw.physics.uiowa.edu/hudson/job/autoplot-javadoc/ws/doc/org/das2/qds/DataSetUtil.html>
  - from org.das2.qds.dataset import DataSetOps
    <http://apps-pw.physics.uiowa.edu/hudson/job/autoplot-javadoc/ws/doc/org/das2/qds/DataSetOps.html>

TODO:

  - sync up with javadoc
  - remove javadoc, this is the authoritative copy

# Order of Operations

Take care with the order of operations. For example,
magnitude(a)\*magnitude(b).gt(0) should be
(magnitude(a)\*magnitude(b)).gt(0).

# Dealing With Jython

Here we point out some annoyances to be aware of.

  - Constructor calls fail to adapt to PyQDataSet. QDataSets are adapted
    to PyQDataSet, which allows ds\[2\] -\> ds.value(2) and all
    operators.
  - Often you have to explicitly convert a number or list into a
    QDataSet. Use the dataset() command.

# Debugging

  - print statements can be used to indicate variable status: "print ds"
  - When the script context is "application context", when an error is
    hit, the script session is live and variable states can be queried.
    In the script editor, highlight an expression, and mouse over to get
    a tooltip. The tooltip shows the value of the expression.
  - Similarly, you can highlite an variable or expression, and
    \[right-click\]-\>Actions-\>Plot. This will send the data highlited
    over to another Autoplot running in server mode. Start up a second
    Autoplot (jnlp won't let you do this, so use the single jar),
    Options-\>Enable Server, on port 12345. The "plot" command exports
    the data as a .qds file and sends a plot command to the Autoplot in
    server mode.
  - to force execution to stop at a given point, I call the undefined
    function "stop" which causes the script session to crash.
  - the peekAt command can be used with a Java debugger (like Netbeans
    or Eclipse) to jump into the debugger with a Java breakpoint.

# Debugging with pdb

Python has a debugging method built-in "pdb", which probably could be
used in Autoplot's scripting environment. However experiments have shown
that it is very easy to loose control of the debugger, potentially
hanging the application. That said, some notes about this should be
recorded here: [developer.jython.pdb](developer.jython.pdb "wikilink")

# Using the console and server mode

The console tab has a command line so that commands can be entered
interactively. For example, start the console tab
(\[menubar\]-\>Options-\>Enable Feature-\>Log Console) and type in at
the AP prompt "plot( '<http://autoplot.org/data/autoplot.dat>' )". This
is the equivalent as typing in the command at the address bar, and also
executing the command in a script. The session persists between
commands, so for example you can type in:

`AP&gt;&nbsp;ds1=&nbsp;randn(100)`

then

`AP&gt;&nbsp;ds2=&nbsp;findgen(100)`

and

`AP&gt;&nbsp;plot(&nbsp;ds1&nbsp;+&nbsp;ds2&nbsp;)`

These are the same commands available in scripts (application context),
documented above.

Autoplot also has a server mode to allow for control from other
processes. For example, the applot command for IDL works by formatting
the dataset to a temporary file and then sending a command to the
Autoplot session to plot data in the file. This server mode is a session
just like the command line session. For example try from a unix command
line:

`unix%&nbsp;wget&nbsp;-O&nbsp;autoplot.jar&nbsp;`&lt;http://autoplot.org/jnlp/latest/autoplot.jar&gt;  
`unix%&nbsp;java&nbsp;-cp&nbsp;autoplot.jar&nbsp;org.autoplot.AutoplotUI&nbsp;--server=12345&nbsp;&amp;`  
`unix%&nbsp;telnet&nbsp;localhost&nbsp;12345`  
`autoplot&gt;&nbsp;ds1=&nbsp;randn(100)`  
`autoplot&gt;&nbsp;ds2=&nbsp;findgen(100)`  
`autoplot&gt;&nbsp;plot(&nbsp;ds1&nbsp;+&nbsp;ds2&nbsp;)`

Note this interface introduces a number of security problems, and may
change.

# SciPy vs Autoplot's Jython

People at U. Iowa are starting to compare Autoplot's Jython with SciPy
to see how close they are. This is a brief list of differences found:

  - SciPy allowed sloppiness at array boundaries, like IDL does. If A
    has 20 elements, and B=\[19,20,21\], then A\[B\] is okay. Autoplot
    does not allow this.
  - "where" returns a rank 1 dataset, SciPy returns a strange array of
    arrays. x = np.where(slice == max(slice))\[0\]\[0\]
  - With Autoplot, it's easy to make lists of arrays instead of lists of
    scalars.
  - Autoplot's methods cannot easily be imported as np, but they should
    be.
  - np.float(spectra\_trim\[:,77\].shape\[0\]) is just
    spectra\_trim.length()
  - pycdf/getDataSet CDF reading is different.

There is an effort to make Jython work with native Python code,
[JyNI](http://jyni.org/), and this is expected to be released around the
same time Jython2.7 is released as a production release.

# Including a standard library

Suppose you have functions you use a lot and want to have them all in
one place. You can make a file with these in it, and use "execfile(f)"
to include those functions. This can also be on a website, so that you
can share code with colleagues. For example:

`f=&nbsp;getFile(&nbsp;'`&lt;http://www-pw.physics.uiowa.edu/~jbf/autoplot/myfunctions.jy&gt;`',monitor)`  
`execfile(&nbsp;f.toString()&nbsp;)&nbsp;`  
  
`print&nbsp;mytotal(&nbsp;dataset([12,14])&nbsp;)&nbsp;`

Will bring in the mytotal function from
<http://www-pw.physics.uiowa.edu/~jbf/autoplot/myfunctions.jy>.

# Importing Jars

Java .jar files can be imported at runtime, as long as Webstart is
\*not\* used. Webstart's security will not allow this, and the error
feedback is poor.

`import&nbsp;sys`  
`addToSearchPath(&nbsp;sys.path,&nbsp;jarurl,&nbsp;monitor&nbsp;)`

where jarurl is a URL like
<http://www-us.apache.org/dist//commons/math/binaries/commons-math3-3.6.1-bin.zip/commons-math3-3.6.1/commons-math3-3.6.1.jar>

# Missing Functions

Functions that should exist but don't appear here and in the sourceforge
bug ticket: <https://sourceforge.net/p/autoplot/bugs/1569/>

