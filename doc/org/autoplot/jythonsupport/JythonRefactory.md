# org.autoplot.jythonsupport.JythonRefactoryProvide one class that manages backwards compatibility as package names
 are changed.  See https://sourceforge.net/p/autoplot/feature-requests/528/
JythonRefactory( )


***
<a name="fixImports"></a>
# fixImports
fixImports( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Convert old names to modern names, for example "org.virbo.autoplot" to
 "org.autoplot".  Autoplot became its own project early on, but the code
 was slow to update.

### Parameters:
s - the script

### Returns:
the script with new names.

<a href="https://github.com/autoplot/dev/search?q=fixImports&unscoped_q=fixImports">[search for examples]</a>

fixImports( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
fixImports( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a><br>
fixImports( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> in, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> name ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a><br>
***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

