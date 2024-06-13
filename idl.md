Using Autoplot in the IDL Environment

Audience: Autoplot users who would like to use the software to read data
into IDL, and to use other Autoplot codes from these environments

# Introduction

Both IDL and MATLAB make it extremely easy to use Java code in these
environments. Autoplot is able to read data from a variety of input
sources using compact URIs to specify data locations, making it useful
accessing digital data. For example, it's difficult to read data from an
Excel worksheet into IDL, but since Autoplot can read this data, it
becomes just as easy to read data from this source as it is a table of
ASCII data. Further, IDL can read data from CDF files, but its low-level
CDF interface makes Autoplot attractive, because you can access data
with just several lines of code. Last, Autoplot can automatically
retrieve and manage data from remote sites via FTP and HTTP, so this
mechanism can be used in IDL and MATLAB as well.

Autoplot contains a number of codes that are useful, in addition to
reading data. For example, Autoplot is able to write data to a number of
data formats, and this code is useful in IDL as well.

# Getting Started

First we need to connect the Autoplot code to the environment. In these
examples, "Unix\>" is used to indicate commands entered into a Unix BASH
shell, and "IDL\>" an IDL v7.0 (or newer) session.

You can verify the Java version by calling a Java method:

`IDL&gt;&nbsp;System=&nbsp;obj_new(&nbsp;'IDLJavaObject$Static$System',&nbsp;'java.lang.System'&nbsp;)`  
`IDL&gt;&nbsp;print,&nbsp;System.getProperty(&nbsp;'java.version'&nbsp;)`  
`1.8.0_131`

You will need at least Java version 1.7.0, and 1.8.0\_102 or better is
needed to access CDAWeb and other https sites. You will need at least
IDL 7.0, and soon 8.4 will be required.

## Connecting the Jar File

In either case, you'll need to download the Autoplot "single jar"
release that is available along with each release of the software. For
example, the release at <http://autoplot.org/jnlp/latest/> has a link to
a single jar version here:
<http://autoplot.org/jnlp/latest/autoplot.jar>. We will download it to
/tmp/autoplot.jar or some location appropriate for your workstation.
This 30 megabyte jar file is similar to a .so file from C/Fortran and
contains compiled code and also needed resources. Note this is a full
Autoplot and can be used from the command line, bypassing the mechanism
normally used to launch Autoplot. If this seems large, consider that
this contains code to read NetCDF, OpenDAP, CDF, Excel, and many other
forms of data.

Note this jar file requires Java 7 and will only work with IDL 8.4 and
newer.

Notes:

  - sometimes you'll see this called a jumbojar, which is the name we
    use for our software and all the libraries it needs, combined into
    one jar file.
  - Latest versions of Autoplot require Java 7, and older versions of
    IDL may still use Java 6. IDL 8.4 is okay, 8.1 will not work with
    v2015a\_6 or newer.
  - IDL 8.1 allows obj.method() as well as obj-\>method(), and this form
    is used here.

### Connecting to IDL

For IDL, the jar file must be connected to the IDL process before
starting the session. This must be a fully-qualified path, because it
will work **inconsistently** if it's not. Using bash:

`Unix&gt;&nbsp;wget&nbsp;-N&nbsp;`&lt;http://autoplot.org/jnlp/latest/autoplot.jar&gt;  
`Unix&gt;&nbsp;export&nbsp;CLASSPATH=autoplot.jar`

And start up a new IDL session and we can test to see that the jar file
is connected:

`IDL&gt;&nbsp;apds=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.autoplot.idlsupport.APDataSet')`  
`%&nbsp;APDataSet&nbsp;v1.6.2`  
`%&nbsp;Java&nbsp;Version&nbsp;1.7.0_25`

## First Read of Data

Suppose you have been using the Autoplot URI (data address)
<http://www.autoplot.org/data/swe-np.xls?column=data&depend0=dep0> to
read data into Autoplot. ![Autoplot can be used to read data into IDL
and MATLAB](idlMatlabInterface.png
"Autoplot can be used to read data into IDL and MATLAB")

Here's the code in IDL. Remember, the CLASSPATH variable must be set in
the Unix environment as described above.

`IDL&gt;&nbsp;apds.setDataSetURI,&nbsp;'`&lt;http://www.autoplot.org/data/swe-np.xls?column=data&amp;depend0=dep0&gt;`'`  
`IDL&gt;&nbsp;apds.doGetDataSet`  
`IDL&gt;&nbsp;print,&nbsp;apds.toString()`  
`data:&nbsp;data[dep0=287]&nbsp;(dimensionless)`  
`dep0:&nbsp;dep0[287]&nbsp;(t1970)&nbsp;(DEPEND_0)`  
`IDL&gt;&nbsp;&nbsp;plot,&nbsp;apds.values()`

This shows a first look at getting data.

## QDataSet in this Interface

This interface is meant to provide access to anything that can be
represented within Autoplot and its internal data model,
[QDataSet](QDataSet "wikilink").

QDataSet is meant to be a simple, uniform data interface that is adapted
to many different syntaxes, including Java, Python, C, IDL and MATLAB.
However, it's more of a guide than a specification, and since both IDL
and MATLAB are slow when many commands are executed, we provide access
to data via arrays rather than individual values as in Java. Also, we
provide access to timetags and other independent data through the one
object. So we say:

`dep0Name=&nbsp;apds.depend(0)&nbsp;&nbsp;&nbsp;;&nbsp;This&nbsp;returns&nbsp;the&nbsp;name&nbsp;of&nbsp;the&nbsp;DEPEND_0&nbsp;property.`  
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
`p=&nbsp;dsp.get('NAME')`  
`print,&nbsp;p.toString()&nbsp;&nbsp;&nbsp;&nbsp;;&nbsp;unfortunately&nbsp;IDL&nbsp;doesn't&nbsp;quite&nbsp;equate&nbsp;Java&nbsp;strings&nbsp;with&nbsp;IDL&nbsp;strings,&nbsp;so&nbsp;you&nbsp;need&nbsp;&quot;toString()&quot;`  
  
`yp=&nbsp;apds.properties(&nbsp;'ds_2'&nbsp;)`  
`p=&nbsp;yp.get('LABEL')`  
`print,&nbsp;p.toString()`

or

`ll=&nbsp;apds.property(&nbsp;'ds_2',&nbsp;'NAME')`  
`print,&nbsp;ll.toString()`

# The Rest of the Reader Interface

What are the X values? They are in some strange unit that the data
source chooses. In this example it is "t1970", which is the number of
non-leap seconds since 1970-Jan-01T00:00. We can specify what units we
want:

`apds.setPreferredUnits,&nbsp;'hours&nbsp;since&nbsp;2007-01-17T00:00'&nbsp;`  
`plot(&nbsp;apds.values('dep0'),&nbsp;apds.values()&nbsp;)&nbsp;`

Here are some example units strings: seconds since 2010-01-01T00:00,
days since 2010-01-01T00:00, Hz, MHz. Note Autoplot's units are not
fully developed, and conversions are not always possible.

We also can work with fill data:

`apds.setFillValue,&nbsp;-999`

This will convert whatever fill is in the dataset to this value. This
saves the developer the time of reading what the fill, validmin, and
validmax are in the QDataSet.

Last, we can add a filter process string:

`apds.setFilter,&nbsp;'|slice1(0)'`

Presently this must be done before the getDataSet call. Future versions
should allow it at any time.

## Length and Slice to access non-qubes

IDL and Matlab have 3-D arrays, but do not support "ragged" arrays of C
and Java, which is also the structure of QDataSets. For example,
qds\[0,\*,\*\] may have size \[50,20\], but qds\[1,\*,\*\] has size
\[40,30\]. For example, the CASSINI RPWS instrument uses this feature of
C and Java (and QDataSet) to represent data from different modes.
Autoplot uses the name "qube" to refer to datasets which are N-D arrays
like you would see in IDL.

To access these ragged arrays, the "slice" method is called instead of
the values method. This will extract data from one slice of the dataset
(qds\[0,\*,\*\]) at a time. (It is guaranteed that slices are qubes.)
The lengths method returns the size of each qube after slicing. The
following code makes the ragged array into a regular array. It also
utilitizes "rank()" which returns the number of indices in the dataset,
and isQube which checks for ragged or qube, and lengths which returns
all the dimensions.

`apds=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.autoplot.idlsupport.APDataSet')`  
`apds.loadDataSet(&nbsp;'vap+inline:ripplesJoinSpectrogramTimeSeries(10)'&nbsp;)`  
`if&nbsp;apds.rank()&nbsp;eq&nbsp;3&nbsp;and&nbsp;not&nbsp;apds.isQube()&nbsp;then&nbsp;begin`  
`&nbsp;&nbsp;n&nbsp;=&nbsp;apds.length()`  
`&nbsp;&nbsp;ndim&nbsp;=&nbsp;lonarr(n,&nbsp;2)`  
`&nbsp;&nbsp;for&nbsp;i&nbsp;=&nbsp;0,&nbsp;n-1&nbsp;do&nbsp;ndim[i,*]&nbsp;=&nbsp;apds.lengths(i)`  
`&nbsp;`  
`&nbsp;&nbsp;data&nbsp;=&nbsp;dblarr(n,&nbsp;max(ndim[*,0]),&nbsp;max(ndim[*,1]))`  
`&nbsp;&nbsp;for&nbsp;i&nbsp;=&nbsp;0,&nbsp;n-1&nbsp;do&nbsp;begin`  
`&nbsp;&nbsp;&nbsp;&nbsp;temp&nbsp;=&nbsp;apds.slice(i)`  
`&nbsp;&nbsp;&nbsp;&nbsp;data[i,0:ndim[i,0]-1,0:ndim[i,1]-1]&nbsp;=&nbsp;temp`  
`&nbsp;&nbsp;endfor`  
`endif&nbsp;else&nbsp;begin`  
`&nbsp;&nbsp;data&nbsp;=&nbsp;apds.values()`  
`endelse`  
  
`help,&nbsp;data`

# Access other Autoplot classes

Other classes Autoplot uses can be accessed. For example,

`sc=&nbsp;OBJ_NEW('IDLjavaObject$ScriptContext',&nbsp;'org.autoplot.ScriptContext')`  
`x=&nbsp;sc.getCompletions(&nbsp;'vap+cdfj:`&lt;http://autoplot.org/data/somedata.cdf&gt;`?')`

lists all the variables in the CDF file.

#### Accessing Aggregation in IDL

`agg=&nbsp;OBJ_NEW('IDLjavaObject$Agg',&nbsp;'org.autoplot.aggregator.AggregatingDataSourceFactory'&nbsp;)`  
`fsm=&nbsp;agg.getFileStorageModel('`&lt;http://autoplot.org/data/agg/efi/$Y/po_k0_efi_$Y$m$d_v$v.cdf&gt;`')`  
`ops=&nbsp;OBJ_NEW('IDLJavaObject$Static$Ops',&nbsp;'org.das2.qds.ops.Ops'&nbsp;)&nbsp;&nbsp;&nbsp;;&nbsp;note&nbsp;static&nbsp;is&nbsp;explained&nbsp;below`  
`ff=&nbsp;fsm.getBestNamesFor(&nbsp;ops.datumRange('1999-12-30/2000-01-04')&nbsp;)&nbsp;&nbsp;&nbsp;;&nbsp;wait&nbsp;for&nbsp;2018-07-18&nbsp;release`  
`print,&nbsp;fsm.getRoot()&nbsp;+&nbsp;ff[0]`

#### Format datasets from IDL

Here's how we can use Autoplot's formatting to export data:

`setenv,&nbsp;'CLASSPATH=autoplot.jar'`  
  
`sc=&nbsp;OBJ_NEW('IDLjavaObject$ScriptContext',&nbsp;'org.autoplot.ScriptContext')`  
`ops=&nbsp;OBJ_NEW('IDLjavaObject$Static$Ops',&nbsp;'org.das2.qds.ops.Ops'&nbsp;)`  
`units=&nbsp;OBJ_NEW('IDLjavaObject$Static$Units',&nbsp;'org.das2.datum.Units'&nbsp;)`  
  
`tt=&nbsp;ops.dataset(&nbsp;dindgen(100),&nbsp;units.lookupUnits(&nbsp;'seconds&nbsp;since&nbsp;1970-01-01T00:00Z'&nbsp;)&nbsp;)`  
`dd=&nbsp;ops.dataset(&nbsp;randomn(s,100)&nbsp;)`  
`dd.putProperty,&nbsp;'DEPEND_0',&nbsp;tt`  
  
`sc.formatDataSet,&nbsp;tt,&nbsp;'/tmp/foo.cdf?tt'`  
`sc.formatDataSet,&nbsp;dd,&nbsp;'/tmp/foo.cdf?dd&amp;append=T'`  

The extension is used to control the output format. Note also that error
feedback is poor, see <https://sourceforge.net/p/autoplot/bugs/768/>. We
should consider adding a wrapper for often-used functions to simplify
this as well.

There's an asynchronous version of the loader, so that multiple things
can be loaded at once, and progress feedback is provided. (TODO:
document this.)

## Static methods in IDL

It's a little non-trivial to use static methods in IDL, but it is
possible. Here is an example showing use of the FileSystem and
FileStorageModel objects, note the $Static$ part in the OBJ\_NEW part:

`Unix&gt;&nbsp;wget&nbsp;-N&nbsp;`&lt;http://autoplot.org/jnlp/latest/autoplot.jar&gt;  
`Unix&gt;&nbsp;export&nbsp;CLASSPATH=autoplot.jar`  
  
`IDL&gt;&nbsp;fs=&nbsp;OBJ_NEW(&nbsp;'IDLJavaObject$Static$FileSystem',&nbsp;'org.das2.util.filesystem.FileSystem'&nbsp;)&nbsp;;&nbsp;provide&nbsp;access&nbsp;to&nbsp;the&nbsp;create&nbsp;command`  
`IDL&gt;&nbsp;afs=&nbsp;fs.create('`&lt;https://emfisis.physics.uiowa.edu/Flight/RBSP-B/L4/&gt;`')&nbsp;;&nbsp;create&nbsp;a&nbsp;filesystem&nbsp;object`  
`IDL&gt;&nbsp;fsm=&nbsp;OBJ_NEW(&nbsp;'IDLjavaObject$Static$FileStorageModel',&nbsp;'org.das2.fsm.FileStorageModel'&nbsp;)`  
`IDL&gt;&nbsp;afsm=&nbsp;fsm.create(afs,'$Y/$m/$d/rbsp-b_WFR-waveform-magnitude_emfisis-L4_$Y$m$d_v$(v,sep).cdf')`  
`IDL&gt;&nbsp;dru=&nbsp;OBJ_NEW(&nbsp;'IDLjavaObject$DatumRangeUtil',&nbsp;'org.das2.datum.DatumRangeUtil'&nbsp;)`  
`IDL&gt;&nbsp;dr=&nbsp;dru.parseTimeRange('2014-02')`  
`IDL&gt;&nbsp;ff=&nbsp;afsm.getFilesFor(&nbsp;dr&nbsp;)`  
`IDL&gt;&nbsp;for&nbsp;i=0,n_elements(ff)-1&nbsp;do&nbsp;print,&nbsp;ff[i].toString()`

And to echo the Java version:

`IDL&gt;&nbsp;System=&nbsp;obj_new(&nbsp;'IDLJavaObject$Static$System',&nbsp;'java.lang.System'&nbsp;)`  
`IDL&gt;&nbsp;print,&nbsp;System.getProperty(&nbsp;'java.version'&nbsp;)`  
`1.8.0_131`

Sometimes we don't want an XWindows dependence caused by login prompt
windows. Set headless property in this case.

`IDL&gt;&nbsp;System=&nbsp;obj_new(&nbsp;'IDLJavaObject$Static$System',&nbsp;'java.lang.System'&nbsp;)`  
`IDL&gt;&nbsp;System.setProperty('java.awt.headless','true')`  
`IDL&gt;&nbsp;apds=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.autoplot.idlsupport.APDataSet')`  
`IDL&gt;&nbsp;apds.loadDataSet,&nbsp;'vap+das2Server:`&lt;http://jupiter.physics.uiowa.edu/das/server?dataset=Juno/FGM/MagComponents&amp;start_time=2017-02-01T00:00:00.000Z&amp;end_time=2017-02-04T00:00:00.000Z&gt;`'`

## Other Examples

This github directory shows an example where Autoplot is used to
download files. See ap\_get\_file.pro:

`&nbsp;`&lt;https://github.com/autoplot/dev/tree/master/demos/2021/20210202&gt;

# Problems

Also:

  - The CLASSPATH problem in IDL is nasty, because you might have
    multiple jar files when autoplot and other libraries are needed. I
    assume this can be done.
  - It seems clear that you'd want to be able to use Autoplot to verify
    data, so applot should accept apds as an argument.

New 2017-March:

  - Java 1.8.102 is required to access CDAWeb, which is beyond the
    version included with recent IDLs. Use:
      - idlde -vm /usr/local/jdk1.8.0\_121/bin/ (NO--THE ON-LINE
        DOCUMENTATION IS WRONG AND THIS REFERS TO THE IDL VIRTUAL
        MACHINE)
      - Link the IDL to a new JRE, as described here:
        <http://www.harrisgeospatial.com/Support/HelpArticles/TabId/185/ArtMID/800/ArticleID/13555/Changing-the-Java-version-used-with-the-IDL-8-Workbench.aspx>
        (LINK IS BROKEN\!)
  - CLASSPATH can be set within the IDL session, with "setenv,
    'CLASSPATH=autoplot.jar'"

# See Also

Here is the nightly test which tells all:
<http://jfaden.net/jenkins/job/autoplot-test024/>

IDL command applot sends data to Autoplot for display:
[developer.applot](developer.applot "wikilink")

# Complete IDL Examples

Remember,

`Unix&gt;&nbsp;export&nbsp;CLASSPATH=/tmp/autoplot.jar`

And here's the first IDL program:

`apds=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.virbo.idlsupport.APDataSet')`  
`apds.setDataSetURI,&nbsp;'`&lt;http://www.autoplot.org/data/swe-np.xls?column=data&amp;depend0=dep0&gt;`'`  
`apds.doGetDataSet`  
`apds.setPreferredUnits,&nbsp;'hours&nbsp;since&nbsp;2007-01-17T00:00'&nbsp;`  
`plot,&nbsp;apds.values(&nbsp;apds.depend(0)&nbsp;),&nbsp;apds.values()`

Accessing aggregated data

`apds=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.virbo.idlsupport.APDataSet')`  
`t=&nbsp;'2011-01-17'`  
`apds.setDataSetURI,&nbsp;'`&lt;http://cdaweb.sci.gsfc.nasa.gov/istp_public/data/ace/swepam/level_2_cdaweb/swe_k0/$Y/ac_k0_swe_$Y$m$d_v$v.cdf?Np&amp;timerange=&gt;`'&nbsp;+&nbsp;t`  
`apds.doGetDataSet`  
`apds.setPreferredUnits,&nbsp;'hours&nbsp;since&nbsp;'+t&nbsp;`  
`plot,&nbsp;apds.values(&nbsp;apds-&gt;depend(0)&nbsp;),&nbsp;apds.values(),&nbsp;xtitle='hours&nbsp;since&nbsp;'+t`

Using slice to get at irregular data

`apds&nbsp;&nbsp;=&nbsp;OBJ_NEW('IDLjavaObject$APDataSet',&nbsp;'org.virbo.idlsupport.APDataSet')`  
`casargs=&nbsp;&quot;-lfdr+ExEw+-mfdr+ExEw+-mfr+13ExEw+-hfr+ABC12EuEvEx+-n+hfr_snd+-n+lp_rswp+-n+bad_data+-n+dpf_zero+-n+mfdr_mfr2+-n+mfr3_hfra+-n+hf1_hfrc+-a+-b+30+-bgday=&quot;`  
`tt=&nbsp;&quot;start_time=2010-01-11T11:15:00.000Z&amp;end_time=2010-01-11T21:45:00.000Z&quot;`  
`KEY=&nbsp;'1234567'&nbsp;;&nbsp;request&nbsp;key&nbsp;from&nbsp;the&nbsp;RPWS&nbsp;group`  
`ds=&nbsp;'das2_1/cassini/cassiniLrfc'`  
`apds.setDataSetURI,&nbsp;'vap+das2server:`&lt;http://www-pw.physics.uiowa.edu/das/das2Server?dataset='+ds+'&amp;key='+KEY+'&amp;'+tt+'&amp;'+casargs&gt;`&nbsp;`  
`apds.doGetDataSet`  
`print,&nbsp;apds.toString()&nbsp;`  
`help,&nbsp;apds.slice(&nbsp;3&nbsp;)`  
`plot,&nbsp;apds.slice(&nbsp;3&nbsp;),&nbsp;/ylog`

Using Autoplot to get a file from the web

`;&nbsp;Copy&nbsp;and&nbsp;paste&nbsp;these&nbsp;lines&nbsp;to&nbsp;the&nbsp;IDL&nbsp;command&nbsp;prompt.`  
  
`setenv,&nbsp;'CLASSPATH=autoplot.jar'&nbsp;&nbsp;;&nbsp;download&nbsp;from&nbsp;`&lt;http://autoplot.org/latest/autoplot.jar&gt;  
`pm=&nbsp;OBJ_NEW(&nbsp;)&nbsp;;&nbsp;like&nbsp;null&nbsp;in&nbsp;Java&nbsp;or&nbsp;None&nbsp;in&nbsp;Jython&nbsp;`  
  
`url=&nbsp;OBJ_NEW(&nbsp;'IDLJavaObject$URL',&nbsp;'java.net.URL',&nbsp;'`&lt;https://emfisis.physics.uiowa.edu/events/rbsp-a/misc-support-files/rbspa-half-orbit-periods2.txt&gt;`'&nbsp;)`  
  
`DataSetURI=&nbsp;OBJ_NEW(&nbsp;'IDLJavaObject$Static$DataSetURI',&nbsp;'org.autoplot.datasource.DataSetURI'&nbsp;)`  
`ff=&nbsp;DataSetURI.downloadResourceAsTempFile(url,pm)`  
`print,&nbsp;ff.toString()`  
  
`openr,&nbsp;lun,&nbsp;ff.toString(),&nbsp;/get_lun`  
`line&nbsp;=&nbsp;&quot;&quot;&nbsp;`  
  
`WHILE&nbsp;NOT&nbsp;EOF(lun)&nbsp;DO&nbsp;BEGIN&nbsp;&amp;&nbsp;$`  
`&nbsp;&nbsp;READF,&nbsp;lun,&nbsp;line&nbsp;&amp;&nbsp;$`  
`&nbsp;&nbsp;print,&nbsp;line`  
`ENDWHILE`

# Previous Documentation

  - Some older scripts show how to pass data to Autoplot from IDL and
    MATLAB through a pipe:
    [1](http://autoplot.svn.sourceforge.net/viewvc/autoplot/autoplot/trunk/VirboAutoplot/src/external/)
  - <http://autoplot.org/wiki/index.php?title=developer&oldid=3660#IDL.2FMATLAB>

