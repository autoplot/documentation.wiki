# org.das2.util.filesystem.Globknown bug: *.java matches ".java". The unix glob behavior is to
 require that a leading . must be explicitly matched.
Glob( )


***
<a name="getGlobFileFilter"></a>
# getGlobFileFilter
getGlobFileFilter( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> glob ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/filechooser/FileFilter.html">javax.swing.filechooser.FileFilter</a>



### Parameters:
glob - a String

### Returns:
javax.swing.filechooser.FileFilter


<a href="https://github.com/autoplot/dev/search?q=getGlobFileFilter&unscoped_q=getGlobFileFilter">[search for examples]</a>

***
<a name="getGlobFromRegex"></a>
# getGlobFromRegex
getGlobFromRegex( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> regex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

converts regex into a glob, as best it can.

### Parameters:
regex - regular expression like "foo.\*\.dat"

### Returns:
a glob like "foo*.dat"

<a href="https://github.com/autoplot/dev/search?q=getGlobFromRegex&unscoped_q=getGlobFromRegex">[search for examples]</a>

***
<a name="getPattern"></a>
# getPattern
getPattern( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> glob ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/regex/Pattern.html">java.util.regex.Pattern</a>

converts a glob into a Pattern.

### Parameters:
glob - a string like '*.dat'

### Returns:
a Pattern for the glob, for example *.dat -> .*\.dat

<a href="https://github.com/autoplot/dev/search?q=getPattern&unscoped_q=getPattern">[search for examples]</a>

***
<a name="getRegex"></a>
# getRegex
getRegex( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> glob ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

converts a glob into a regex.

### Parameters:
glob - a String

### Returns:
the regular expression that implements, like 'foo.*\.dat'

<a href="https://github.com/autoplot/dev/search?q=getRegex&unscoped_q=getRegex">[search for examples]</a>

***
<a name="unGlob"></a>
# unGlob
unGlob( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileSystem.html">org.das2.util.filesystem.FileSystem</a> fs, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> glob ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/FileObject.html">org.das2.util.filesystem.FileObject</a>

unglob the glob into an array of the matching FileObjects.
 See sftp://papco.org/home/jbf/ct/autoplot/script/demos/filesystem/unGlobDemo.jy

### Parameters:
fs - the filesystem
<br>glob - the glob, such as '/*.gif'

### Returns:
an array of FileObjects that match the glob.

<a href="https://github.com/autoplot/dev/search?q=unGlob&unscoped_q=unGlob">[search for examples]</a>

