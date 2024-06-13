Using Autoplot in the Python Environment, using JPype.

Audience: Autoplot users who would like to use the software to read data
into Python, and to use other Autoplot codes from these environments

See also: [help.jython](help.jython "wikilink") which is the Java-based
version of Python which is used to script Autoplot.

# Introduction

**More recent versions of Python (e.g 3.8 on Linux) are not able to use
these steps. Updates to this documentation are coming. See
<https://github.com/autoplot/python/blob/master/README.rst>**

Both IDL and MATLAB make it extremely easy to use Java code in these
environments. Autoplot is able to read data from a variety of input
sources using compact URIs to specify data locations, making it useful
accessing digital data. For example, it's difficult to read data from an
Excel worksheet into IDL, but since Autoplot can read this data, it
becomes just as easy to read data from this source as it is a table of
ASCII data. Further, Matlab can read data from CDF files, but its
low-level CDF interface makes Autoplot attractive, because you can
access data with just several lines of code. Last, Autoplot can
automatically retrieve and manage data from remote sites via FTP and
HTTP, so this mechanism can be used in IDL and MATLAB as well.

Autoplot contains a number of codes that are useful, in addition to
reading data. For example, Autoplot is able to write data to a number of
data formats, and this code is useful in Matlab as well.

JPype is a Python library that bridges Java to native Python, and it is
used to provide this functionality to Python as well.

# Getting Started

First we need to connect the Autoplot code to the environment. In these
examples, "Unix\>" is used to indicate commands entered into a Unix BASH
shell, and "\>\>\>" a (native) Python 2.6 session.

## Installing JPype

JPype is the bridge that allows Python to talk to Java codes, and
Autoplot. First we'll have to install it.

`Unix&gt;&nbsp;#&nbsp;go&nbsp;to&nbsp;SourceForge&nbsp;`&lt;https://sourceforge.net/projects/jpype/&gt;`&nbsp;and&nbsp;download&nbsp;JPype.&nbsp;&nbsp;File&nbsp;is&nbsp;JPype-0.5.4.2.zip&nbsp;`  
`Unix&gt;&nbsp;#&nbsp;unzip&nbsp;it`  
`Unix&gt;&nbsp;cd&nbsp;&nbsp;JPype-0.5.4.2`  
`Unix&gt;&nbsp;export&nbsp;JAVA_HOME=/usr/local/jdk1.8`  
`Unix&gt;&nbsp;python&nbsp;setup.py&nbsp;build&nbsp;`  
`Unix&gt;&nbsp;python&nbsp;setup.py&nbsp;install&nbsp;--home=~&nbsp;`  
`Unix&gt;&nbsp;ls&nbsp;~/lib64/python/&nbsp;`  
`Unix&gt;&nbsp;export&nbsp;PYTHONPATH=~/lib64/python&nbsp;`  
`Unix&gt;&nbsp;python`  
`&gt;&gt;&gt;&nbsp;from&nbsp;jpype&nbsp;import&nbsp;startJVM,&nbsp;JPackage&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;verify&nbsp;that&nbsp;we&nbsp;can&nbsp;import&nbsp;it&nbsp;without&nbsp;ImportError`

### Ubuntu Linux Notes

I had to install python-dev:

  - sudo apt-get install python-dev

The "egg" was installed in \~/lib/python, not \~/lib64/python.

### Mac notes

On a Mac, you have to do some other bits.

  - the jpype build refers to a bunch of -I folders, and you need to
    make links from the actual locations to these names.
  - cd /Library/Java/, sudo ln -s
    JavaVirtualMachines/jdk1.8.0\_31.jdk/Contents/Home Home
  - export JAVA\_HOME=/Library/Java/Home
  - "jni\_md.h" needs to be linked
  - the "startJVM" command below will need to be pointed at
    libjvm.dylib.

## Using pip

Larry at The University of Iowa succeeded in using pip to install:

`yum&nbsp;-y&nbsp;install&nbsp;python-pip`  
`pip2.6&nbsp;install&nbsp;jpype1`

## Using condas

Using Anaconda and Spyder, I was able to add jpype and then run the
scripts from the command line:

`./conda&nbsp;install&nbsp;-c&nbsp;conda-forge&nbsp;jpype1`

## Connecting the Jar File

In either case, you'll need to download the Autoplot "single jar"
release that is available along with each release of the software. For
example, the release at <http://autoplot.org/jnlp/latest/> has a link to
a single jar version here:
<http://autoplot.org/jnlp/latest/autoplot.jar>. This 25 megabyte jar
file is similar to a .so file from C and Fortran, and contains compiled
code and also needed resources. Note this is a full Autoplot and can be
used from the command line, bypassing the mechanism normally used to
launch Autoplot. If this seems large, consider that this contains code
to read NetCDF, OpenDAP, CDF, Excel, and many other forms of data.

### Connecting to Python

Python is able to add the jar after the session is started, with the
plugin jpype. You'll have to use your JRE location (Java 7 is required),
and autoplot.jar can be downloaded from
<http://autoplot.org/latest/autoplot.jar>

`&gt;&gt;&gt;&nbsp;from&nbsp;jpype&nbsp;import&nbsp;*`  
`&gt;&gt;&gt;&nbsp;startJVM(getDefaultJVMPath(),'-Djava.class.path=/tmp/autoplot.jar')`  
`&gt;&gt;&gt;&nbsp;org=&nbsp;JPackage(&quot;org&quot;)`  
`&gt;&gt;&gt;&nbsp;apds&nbsp;=&nbsp;org.autoplot.idlsupport.APDataSet()`  
`QDataSetBridge&nbsp;v2.1.0`  
`APDataSet&nbsp;v1.5.0`

If you are using Spyder, note Spyder keeps the Python session open, and
you only need to start the JVM once. So here is a code which addresses
the issue:

`try:`  
`&nbsp;&nbsp;&nbsp;startJVM('/usr/local/jdk1.8/jre/lib/amd64/server/libjvm.so','-Djava.class.path=/tmp/autoplot.jar')`  
`except:`  
`&nbsp;&nbsp;&nbsp;print&nbsp;'JVM&nbsp;already&nbsp;started'`

At <https://github.com/autoplot/python>, we have a project which hopes
to make use in Python as easy as possible. This can be downloaded and
added to Python by hand, or using pip, it's:

`pip&nbsp;install&nbsp;autoplot`

This will make things more like use in Matlab, where the jar file is
downloaded and JVM automatically started:

`&gt;&gt;&gt;&nbsp;from&nbsp;autoplot&nbsp;import&nbsp;javaaddpath`  
`&gt;&gt;&gt;&nbsp;org=&nbsp;javaaddpath('`&lt;http://autoplot.org/devel/autoplot.jar&gt;`')`  
`&gt;&gt;&gt;&nbsp;apds&nbsp;=&nbsp;org.autoplot.idlsupport.APDataSet()`

## First Read of Data

Suppose you have been using the Autoplot URI (data address)
<http://autoplot.org/data/swe-np.xls?column=data&depend0=dep0> to read
data into Autoplot.

`&gt;&gt;&gt;&nbsp;apds.setDataSetURI(&nbsp;'`&lt;http://autoplot.org/data/swe-np.xls?column=data&amp;depend0=dep0&gt;`'&nbsp;)`  
`&gt;&gt;&gt;&nbsp;apds.doGetDataSet()`  
  
`&gt;&gt;&gt;&nbsp;print(&nbsp;apds.toString()&nbsp;)`  
<http://autoplot.org/data/swe-np.xls?column=data&depend0=dep0>  
`data:&nbsp;data[dep0=288]&nbsp;(dimensionless)`  
`dep0:&nbsp;dep0[288]&nbsp;(days&nbsp;since&nbsp;1899-12-30T00:00:00.000Z)&nbsp;(DEPEND_0)`  
  
`&gt;&gt;&gt;&nbsp;vv=&nbsp;apds.values()`  
`&gt;&gt;&gt;&nbsp;print(&nbsp;vv[0]&nbsp;)`  
`3.4716999530792236`

## QDataSet in this Interface

This interface is meant to provide access to anything that can be
represented within Autoplot and its internal data model,
[QDataSet](QDataSet "wikilink").

QDataSet is meant to be a simple, uniform data interface that is adapted
to many different syntaxes, including Java, Python, C, IDL and MATLAB.
However, it's more of a guide than a specification, and since Python
(and IDL and Matlab) are slow when many commands are executed, we
provide access to data via arrays rather than individual values as in
Java. Also, we provide access to timetags and other independent data
through the one object. This should simplify use in the environments.
For example, we say:

`dep0Name=&nbsp;apds.depend(0)`  
`x=&nbsp;apds.values(&nbsp;dep0Name&nbsp;)`

or

`x=&nbsp;apds.values(&nbsp;apds.depend(0)&nbsp;)`

Another difference is that the apds is mutable, meaning its state can be
changed, whereas QDataSets are generally immutable. For example, you can
tell the apds what your preferred units are, affecting what is returned
by the values() command.

# DataSet Properties

You can access the dataset properties like so:

`dsp=&nbsp;apds.properties(&nbsp;)`  
`print&nbsp;dsp.get('NAME')`  
  
`yp=&nbsp;apds.properties(&nbsp;'dep0'&nbsp;)`  
`print&nbsp;yp.get('UNITS')&nbsp;`

or

`print&nbsp;apds.property(&nbsp;'dep0',&nbsp;'UNITS'&nbsp;)`

# The Rest of the Reader Interface

What are the X values? They are in some strange unit that the data
source chooses. In this example it is "days since
1899-12-30T00:00:00.000Z". We can specify what units we want:

`apds.setPreferredUnits(&nbsp;'hours&nbsp;since&nbsp;2007-01-17T00:00'&nbsp;)`  
`import&nbsp;numpy&nbsp;as&nbsp;np`  
`import&nbsp;matplotlib.pyplot&nbsp;as&nbsp;plt`  
`plt.plot(&nbsp;apds.values('dep0'),&nbsp;apds.values(),&nbsp;'.-'&nbsp;)&nbsp;`  
`plt.show(&nbsp;)&nbsp;`

Here are some example units strings: seconds since 2010-01-01T00:00,
days since 2010-01-01T00:00, Hz, MHz. Note Autoplot's units are not
fully developed, and conversions are not always possible.

We also can work with fill data:

`apds.setFillDouble(&nbsp;-999&nbsp;)`

This will convert whatever fill is in the dataset to this value. This
saves the developer the time of reading what the fill, validmin, and
validmax are in the QDataSet.

The Autoplot package provides a means to read the time values as
datetime64.

`vv=&nbsp;to_ndarray(&nbsp;apds,&nbsp;'DST'&nbsp;)`  
`tt=&nbsp;toDateTime(&nbsp;apds,&nbsp;'Epoch'&nbsp;)`  
`plt.plot(&nbsp;tt,&nbsp;vv&nbsp;)`

# Access other Autoplot classes

Other classes Autoplot uses can be accessed. For example,

`import&nbsp;jpype`  
`jpype.startJVM(&nbsp;jpype.getDefaultJVMPath(),'-Djava.class.path=/tmp/autoplot.jar'&nbsp;)`  
`org=&nbsp;jpype.JPackage(&quot;org&quot;)`  
`sc=&nbsp;org.autoplot.ScriptContext`  
`x=&nbsp;sc.getCompletions(&nbsp;'`&lt;http://autoplot.org/data/somedata.cdf&gt;`?')`

lists all the variables in the CDF file.

#### Format datasets from Python

Here's how we can use Autoplot's formatting to export data:

`from&nbsp;autoplot&nbsp;import&nbsp;*`  
`org=&nbsp;javaaddpath('`&lt;http://autoplot.org/jnlp/devel/autoplot.jar&gt;`')`  
`dsu=&nbsp;org.das2.qds.DataSetUtil`  
`ops=&nbsp;org.das2.qds.ops.Ops&nbsp;&nbsp;&nbsp;#&nbsp;note&nbsp;these&nbsp;must&nbsp;point&nbsp;to&nbsp;a&nbsp;Java&nbsp;class,&nbsp;unlike&nbsp;Matlab.`  
`ds=&nbsp;dsu.asDataSet(&nbsp;ops.link(&nbsp;ops.timegen('1999-01-01T00:00Z',&nbsp;'1s',&nbsp;200&nbsp;),&nbsp;ops.randomu(&nbsp;0,&nbsp;200&nbsp;)&nbsp;)&nbsp;)`  
`sc=&nbsp;org.autoplot.ScriptContext`  
`sc.formatDataSet(&nbsp;ds,&nbsp;'/tmp/foo.xls'&nbsp;)`

TODO: use a NumPy array. This doesn't work for me.

#### adapt NumPy

Here's with a numpy array. The trick here is you have to convert it to a
list first.

``` python
import numpy,jpype
from autoplot import javaaddpath
org= javaaddpath( 'http://autoplot.org/jnlp/latest/autoplot.jar' )

nn= numpy.zeros( (20) )
aa= jpype.JArray(jpype.JFloat,1)(nn.tolist())
dataset= org.das2.qds.ops.Ops.dataset
ds= dataset(aa)
sc= org.autoplot.ScriptContext
sc.formatDataSet( ds, '/tmp/oneD.cdf' )
```

I had trouble with the two-D case (numpy.zeros(20,30)).

## Static methods in Python

`fs=&nbsp;org.das2.util.filesystem.FileSystem`  
`afs=&nbsp;fs.create('`&lt;https://emfisis.physics.uiowa.edu/Flight/RBSP-B/L4/&gt;`')&nbsp;`  
`fsm=&nbsp;org.das2.fsm.FileStorageModel`  
`afsm=&nbsp;fsm.create(afs,'$Y/$m/$d/rbsp-b_WFR-waveform-magnitude_emfisis-L4_$Y$m$d_v$(v,sep).cdf')`  
`dru=&nbsp;org.das2.datum.DatumRangeUtil`  
`dr=&nbsp;dru.parseTimeRange('2014-02')`  
`ff=&nbsp;afsm.getFilesFor(&nbsp;dr&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;this&nbsp;will&nbsp;download&nbsp;all&nbsp;files&nbsp;in&nbsp;the&nbsp;interval`  
`for&nbsp;f&nbsp;in&nbsp;ff:&nbsp;print&nbsp;f.toString()`

# Problems

See <http://autoplot.org/idl#Problems>.

  - JPype doesn't let you call overloaded methods, so setFillValue()
    doesn't work. Instead use setFillDouble and setFillFloat, which are
    available in the latest devel release.

# See Also

Here is the nightly test which tells all:
<http://jfaden.net/jenkins/job/autoplot-test024/>

We've made a pip package which include javaaddpath to make it more like
Matlab, where the autoplot.jar download is handled. See
<https://github.com/autoplot/python/>

# Complete Python Examples

This example assumes you have jpype and matplotlib installed:

`javalib=&nbsp;'/usr/local/jdk1.8/jre/lib/amd64/server/libjvm.so'&nbsp;#&nbsp;you&nbsp;will&nbsp;need&nbsp;to&nbsp;set&nbsp;this&nbsp;to&nbsp;your&nbsp;JVM`  
  
`from&nbsp;jpype&nbsp;import&nbsp;*`  
`import&nbsp;urllib`  
`urllib.urlretrieve(&nbsp;'`&lt;http://autoplot.org/jnlp/latest/autoplot.jar&gt;`',&nbsp;'/tmp/autoplot.jar'&nbsp;)`  
`startJVM(&nbsp;javalib,'-Djava.class.path=/tmp/autoplot.jar')`  
`org=&nbsp;JPackage(&quot;org&quot;)`  
`apds=&nbsp;org.autoplot.idlsupport.APDataSet()`  
`t=&nbsp;'2018-01-17'`  
`apds.setDataSetURI(&nbsp;'`&lt;http://cdaweb.gsfc.nasa.gov/sp_phys/data/ace/swepam/level_2_cdaweb/swe_k0/$Y/ac_k0_swe_$Y$m$d_v$v.cdf?Np&amp;timerange=&gt;`'&nbsp;+&nbsp;t&nbsp;);`  
`apds.doGetDataSet()`  
`apds.setPreferredUnits(&nbsp;'hours&nbsp;since&nbsp;'+t&nbsp;)`  
`print&nbsp;apds.toString()`  
`#&nbsp;`&lt;http://cdaweb.gsfc.nasa.gov/sp_phys/data/ace/swepam/level_2_cdaweb/swe_k0/$Y/ac_k0_swe_$Y$m$d_v$v.cdf?Np&amp;timerange=2018-01-17&gt;  
`#&nbsp;Np:&nbsp;Np[Epoch=288]&nbsp;(#/cc)`  
`#&nbsp;Epoch:&nbsp;Epoch[288]&nbsp;(cdfEpoch)&nbsp;(DEPEND_0)`  
`import&nbsp;numpy&nbsp;as&nbsp;np`  
`import&nbsp;matplotlib.pyplot&nbsp;as&nbsp;plt`  
`plt.plot(&nbsp;apds.values('Epoch'),&nbsp;apds.values(),&nbsp;'.-'&nbsp;)`  
`plt.show()`

Here's a Juno example which was crashing Python with an old version of
jpype:

`javalib=&nbsp;'/usr/local/jdk1.8/jre/lib/amd64/server/libjvm.so'&nbsp;#&nbsp;you&nbsp;will&nbsp;need&nbsp;to&nbsp;set&nbsp;this&nbsp;to&nbsp;your&nbsp;JVM`  
  
`from&nbsp;jpype&nbsp;import&nbsp;*`  
`import&nbsp;urllib`  
`urllib.urlretrieve(&nbsp;'`&lt;http://autoplot.org/jnlp/devel/autoplot.jar&gt;`',&nbsp;'/tmp/autoplot.jar'&nbsp;)`  
`startJVM(&nbsp;javalib,'-Djava.class.path=/tmp/autoplot.jar')`  
`org=&nbsp;JPackage(&quot;org&quot;)`  
`apds=&nbsp;org.autoplot.idlsupport.APDataSet()&nbsp;&nbsp;`  
`apds.loadDataSet(&nbsp;'vap+das2Server:`&lt;http://jupiter.physics.uiowa.edu/das/server?dataset=Juno/FGM/ElectronCyclotron&amp;start_time=2017-02-01T00:00:00.000Z&amp;end_time=2017-02-04T00:00:00.000Z&gt;`'&nbsp;)`  
`apds.setPreferredUnits(&nbsp;'hours&nbsp;since&nbsp;2017-02-01T00:00:00.000'&nbsp;)`  
`import&nbsp;numpy&nbsp;as&nbsp;np`  
`import&nbsp;matplotlib.pyplot&nbsp;as&nbsp;plt`  
`plt.plot(&nbsp;apds.values('ds_1'),&nbsp;apds.values('fce'),&nbsp;'.-'&nbsp;)`  
`plt.show()`

I believe this has something to do with the length of the data. If I
load just the first 100000 points, it's fine. plt.plot( xx\[0:\],
yy\[0:\] ) gives a message about "signed integer is greater than
maximum". plt.plot(xx,yy) hangs. TODO: This Juno source is
password-protected anyway, so switch to an open a smaller dataset. See
also <https://sourceforge.net/p/autoplot/bugs/2012/> .

# Error Messages

'No matching overloads found.' this happens when you forget the (), for
example with apds= org.autoplot.idlsupport.APDataSet().

