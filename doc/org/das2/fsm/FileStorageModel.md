# org.das2.fsm.FileStorageModelRepresents a method for storing data sets in a set of files by time.  The
 client provides a regex for the files and how each group of the regex is
 interpreted as a time digit.  The model can then be used to provide the set
 of files that cover a time range, etc.

 This new implementation uses a TimeParser object to more quickly process 
 file names.
***
<a name="cacheCleanup"></a>
# cacheCleanup
cacheCleanup(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

remove files that have been identified as old versions.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=cacheCleanup&unscoped_q=cacheCleanup">[search for examples]</a>

***
<a name="containsFile"></a>
# containsFile
containsFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the file came (or could come) from this FileStorageModel.

### Parameters:
file - the file

### Returns:
true if the file came (or could come) from this FileStorageModel.

<a href="https://github.com/autoplot/dev/search?q=containsFile&unscoped_q=containsFile">[search for examples]</a>

***
<a name="create"></a>
# create
create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> template ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a>

creates a FileStorageModel for the given template, which uses:
 <pre>%Y-%m-%dT%H:%M:%S.%{milli}Z";
    %Y  4-digit year
    %m  2-digit month
    %d  2-digit day of month
    %j  3-digit day of year
    %H  2-digit Hour
    %M  2-digit Minute
    %S  2-digit second
    %v  best version by number  Also %(v,sep) for 4.3.2  or %(v,alpha)
    %{milli}  3-digit milliseconds </pre>
 product_$(o,id=ftp://stevens.lanl.gov/pub/projects/rbsp/autoplot/orbits/rbspa_pp).png

### Parameters:
root - FileSystem source of the files.
<br>template - describes how filenames are constructed.  This is converted to a regular expression and may contain regex elements without groups.  The
   string may contain $ instead of percents as long as there are no percents in the string.

### Returns:
a newly-created FileStorageModel.

<a href="https://github.com/autoplot/dev/search?q=create&unscoped_q=create">[search for examples]</a>

create( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> template, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> fieldName, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/TimeParser/FieldHandler.html">org.das2.datum.TimeParser.FieldHandler</a> fieldHandler ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a><br>
***
<a name="generateNamesFor"></a>
# generateNamesFor
generateNamesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

generate the names of the files that would cover this range.  This was
 taken from Autoplot's org.virbo.jythonsupport.Util.  
 TODO: versioning, etc.

### Parameters:
range - the time range to cover.

### Returns:
the string names, each in the context of the filesystem.

<a href="https://github.com/autoplot/dev/search?q=generateNamesFor&unscoped_q=generateNamesFor">[search for examples]</a>

***
<a name="getBestFilesFor"></a>
# getBestFilesFor
getBestFilesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the best files found for the range, without progress feedback.

### Parameters:
targetRange - a DatumRange

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File[].html">java.io.File[]</a>


<a href="https://github.com/autoplot/dev/search?q=getBestFilesFor&unscoped_q=getBestFilesFor">[search for examples]</a>

getBestFilesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a><br>
***
<a name="getBestNamesFor"></a>
# getBestNamesFor
getBestNamesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the names in the range, minding version numbers, or all available 
 names if the range is null.  This will list directories.

### Parameters:
targetRange - range limit, or null.
<br>monitor - a ProgressMonitor

### Returns:
array of names within the system.

<a href="https://github.com/autoplot/dev/search?q=getBestNamesFor&unscoped_q=getBestNamesFor">[search for examples]</a>

getBestNamesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getCacheTagFor"></a>
# getCacheTagFor
getCacheTagFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a> fsm, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> names ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a>



### Parameters:
fsm - a FileStorageModel
<br>range - a DatumRange
<br>names - a java.lang.String[]

### Returns:
org.das2.datum.CacheTag


<a href="https://github.com/autoplot/dev/search?q=getCacheTagFor&unscoped_q=getCacheTagFor">[search for examples]</a>

getCacheTagFor( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a> fsm, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> files ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/CacheTag.html">org.das2.datum.CacheTag</a><br>
***
<a name="getChildFileSystem"></a>
# getChildFileSystem
getChildFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> child, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

return a child filesystem, with special code for LocalFileSystems to support
 Windows.  TODO: look into .zip child.

### Parameters:
root - a FileSystem
<br>child - a String
<br>monitor - a ProgressMonitor

### Returns:
the FileSystem
### See Also:
<a href='https://sourceforge.net/p/autoplot/bugs/2132'>https://sourceforge.net/p/autoplot/bugs/2132</a> <br>

<a href="https://github.com/autoplot/dev/search?q=getChildFileSystem&unscoped_q=getChildFileSystem">[search for examples]</a>

***
<a name="getField"></a>
# getField
getField( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> field, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the field value for the given name.  For example, if the spec
 is $Y/$m/$d/$Y$m$d_v$(v,sep).dat and the name matched is 2014/04/04/20140404_v2.3.dat
 then calling this for the field "v" would result in "2.3"  This should not
 be used to retrieve fields that are components of the time range, such as 
 $Y or $m.

### Parameters:
field - field, for example "v"
<br>name - name, for example 2014/04/04/20140404_v2.3.dat

### Returns:
the field value, for example, "2.3" when the spec is $Y/$m/$d/$Y$m$d_v$v.dat

<a href="https://github.com/autoplot/dev/search?q=getField&unscoped_q=getField">[search for examples]</a>

***
<a name="getFileFor"></a>
# getFileFor
getFileFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

download the file for the given name within the filesystem.

### Parameters:
name - the name within the filesystem.

### Returns:
null or a local file which can be opened.

<a href="https://github.com/autoplot/dev/search?q=getFileFor&unscoped_q=getFileFor">[search for examples]</a>

getFileFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a><br>
***
<a name="getFileSystem"></a>
# getFileSystem
getFileSystem(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a>

return the filesystem used to implement this.

### Returns:
filesystem

<a href="https://github.com/autoplot/dev/search?q=getFileSystem&unscoped_q=getFileSystem">[search for examples]</a>

***
<a name="getFilenameFor"></a>
# getFilenameFor
getFilenameFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> start, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Datum.html">Datum</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a filename that would intersect the range.  Note this file
 may not actually exist.  This may be used to quantize the range.
 The template may not contain versions.

### Parameters:
start - a Datum
<br>end - a Datum

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getFilenameFor&unscoped_q=getFilenameFor">[search for examples]</a>

***
<a name="getFilesFor"></a>
# getFilesFor
getFilesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>



### Parameters:
targetRange - a DatumRange

### Returns:
java.io.File[]


<a href="https://github.com/autoplot/dev/search?q=getFilesFor&unscoped_q=getFilesFor">[search for examples]</a>

getFilesFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> names, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a><br>
getFilesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a><br>
***
<a name="getNameFor"></a>
# getNameFor
getNameFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Provides a way to recover the model name of a file.  The returned File from getFilesFor can be anywhere,
 so it would be good to provide a way to get it back into a FSM name.  For example, a filesystem
 might download the remote file to a cache directory, which is the File that is provided to the
 client, sometimes the client will need to recover the name of the corresponding FileObject, so
 this maps the File back to the name.

### Parameters:
file - the file

### Returns:
the canonical name of the file.

<a href="https://github.com/autoplot/dev/search?q=getNameFor&unscoped_q=getNameFor">[search for examples]</a>

***
<a name="getNamesFor"></a>
# getNamesFor
getNamesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the names in the range, or all names if the range is null.

### Parameters:
targetRange - range limit, or null.

### Returns:
array of names within the system.

<a href="https://github.com/autoplot/dev/search?q=getNamesFor&unscoped_q=getNamesFor">[search for examples]</a>

getNamesFor( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> targetRange, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getParent"></a>
# getParent
getParent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a>

returns the parent or null if none exists.  None will exist when there
 are no more wildcards. (/home/foo/$Y/$m-$d.dat has parent /home/foo/$Y
 which has parent null.)

### Returns:
parent or null.

<a href="https://github.com/autoplot/dev/search?q=getParent&unscoped_q=getParent">[search for examples]</a>

***
<a name="getRangeFor"></a>
# getRangeFor
getRangeFor( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the time range represented by this name.

### Parameters:
name - like 2013-10-31

### Returns:
the timerange representing the day 2013-10-31

<a href="https://github.com/autoplot/dev/search?q=getRangeFor&unscoped_q=getRangeFor">[search for examples]</a>

***
<a name="getRepresentativeFile"></a>
# getRepresentativeFile
getRepresentativeFile( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return a random file from the FSM, which can be used to represent a typical file.  For
 example, we need to look at metadata to see what is available.

### Parameters:
monitor - progress monitor in case a file must be downloaded.

### Returns:
a reference to the file within the FileSystem, or null if one is not found.

<a href="https://github.com/autoplot/dev/search?q=getRepresentativeFile&unscoped_q=getRepresentativeFile">[search for examples]</a>

getRepresentativeFile( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> childRegex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
getRepresentativeFile( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> childRegex, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
getRepresentativeFile( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/fsm/FileStorageModel.html">org.das2.fsm.FileStorageModel</a> ths, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> monitor, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> childRegex, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> range, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> depth ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="getRoot"></a>
# getRoot
getRoot(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the root of the filesystem as a string.

### Returns:
the root of the filesystem as a string.

<a href="https://github.com/autoplot/dev/search?q=getRoot&unscoped_q=getRoot">[search for examples]</a>

***
<a name="hasField"></a>
# hasField
hasField( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> field ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

returns true if the parser has the field.

### Parameters:
field - e.g. "x"

### Returns:
true if the parser has the field.

<a href="https://github.com/autoplot/dev/search?q=hasField&unscoped_q=hasField">[search for examples]</a>

***
<a name="quantize"></a>
# quantize
quantize( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> timeRange ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

return the timerange that contains the given timerange and
 exactly contains a set of granules.
 
 This needs to be synchronized because the timeParser.

### Parameters:
timeRange - arbitrary time range

### Returns:
list of file timeranges covering file input timeRange.

<a href="https://github.com/autoplot/dev/search?q=quantize&unscoped_q=quantize">[search for examples]</a>

***
<a name="setContext"></a>
# setContext
setContext( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a> trdr ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

set the datum range giving context to the files.  For example,
 filenames are just $H$M$S.dat, and the context is "Jan 17th, 2015"

### Parameters:
trdr - the context

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setContext&unscoped_q=setContext">[search for examples]</a>

***
<a name="splitIndex"></a>
# splitIndex
splitIndex( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> surl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

This returns the index splitting the static part of the filename from the templated part.
 For example, http://autoplot.org/data/C1_CP_EDI_EGD__$Y$m$d_V$v.cef is split into:<br>
 <pre>http://autoplot.org/data/
C1_CP_EDI_EGD__$Y$m$d_V$v.cef</pre> and
 http://emfisis.physics.uiowa.edu/Flight/RBSP-A/Quick-Look/$Y/$m/$d/rbsp-a_magnetometer_4sec-gsm_emfisis-Quick-Look_$Y$m$d_v$(v,sep).cdf:<br>
 <pre>http://emfisis.physics.uiowa.edu/Flight/RBSP-A/Quick-Look/
$Y/$m/$d/rbsp-a_magnetometer_4sec-gsm_emfisis-Quick-Look_$Y$m$d_v$(v,sep).cdf</pre>
 <tt></tt><br>

 <p>
 This new version uses regexs and is more complete than versions found in Autoplot, and they should
 eventually use this instead.  Note the Autoplot one returns the index of the last /, whereas this
 returns that index plus one.
 </p>
 
 <p>Taken from Autoplot's AggregatingDataSourceFactory, where Autoplot just has a URI and needs to get a file list.
 See also org/autoplot/pngwalk/WalkUtil.java splitIndex, which also allows wildcards like *.</p>

### Parameters:
surl - a string like http://autoplot.org/data/C1_CP_EDI_EGD__$Y$m$d_V$v.cef

### Returns:
an integer indicating the split index, so that surl.substring(0,i) includes the slash.

<a href="https://github.com/autoplot/dev/search?q=splitIndex&unscoped_q=splitIndex">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

