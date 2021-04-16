# org.das2.qds.util.dd.SimpleCharStreamAn implementation of interface CharStream, where the stream is assumed to
 contain only ASCII characters (without unicode processing).
SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding )
Constructor.

SimpleCharStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream )
Constructor.

***
<a name="staticFlag"></a>
# staticFlag

Whether parser is static.

***
<a name="bufpos"></a>
# bufpos

Position in buffer.

***
<a name="BeginToken"></a>
# BeginToken
BeginToken(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a>

Start.

### Returns:
char


<a href="https://github.com/autoplot/dev/search?q=BeginToken&unscoped_q=BeginToken">[search for examples]</a>

***
<a name="Done"></a>
# Done
Done(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Reset buffer when finished.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=Done&unscoped_q=Done">[search for examples]</a>

***
<a name="GetImage"></a>
# GetImage
GetImage(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Get token literal value.

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=GetImage&unscoped_q=GetImage">[search for examples]</a>

***
<a name="GetSuffix"></a>
# GetSuffix
GetSuffix( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> len ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a>

Get the suffix.

### Parameters:
len - a int

### Returns:
char[]


<a href="https://github.com/autoplot/dev/search?q=GetSuffix&unscoped_q=GetSuffix">[search for examples]</a>

***
<a name="ReInit"></a>
# ReInit
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Reinitialise.

### Parameters:
dstream - a Reader
<br>startline - a int
<br>startcolumn - a int
<br>buffersize - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=ReInit&unscoped_q=ReInit">[search for examples]</a>

ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/Reader.html">java.io.Reader</a> dstream ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> buffersize ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> encoding, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/InputStream.html">java.io.InputStream</a> dstream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startline, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> startcolumn ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="adjustBeginLineColumn"></a>
# adjustBeginLineColumn
adjustBeginLineColumn( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> newLine, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> newCol ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Method to adjust line and column numbers for the start of a token.

### Parameters:
newLine - a int
<br>newCol - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=adjustBeginLineColumn&unscoped_q=adjustBeginLineColumn">[search for examples]</a>

***
<a name="backup"></a>
# backup
backup( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> amount ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Backup a number of characters.

### Parameters:
amount - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=backup&unscoped_q=backup">[search for examples]</a>

***
<a name="getBeginColumn"></a>
# getBeginColumn
getBeginColumn(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get token beginning column number.

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getBeginColumn&unscoped_q=getBeginColumn">[search for examples]</a>

***
<a name="getBeginLine"></a>
# getBeginLine
getBeginLine(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get token beginning line number.

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getBeginLine&unscoped_q=getBeginLine">[search for examples]</a>

***
<a name="getColumn"></a>
# getColumn
getColumn(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getColumn&unscoped_q=getColumn">[search for examples]</a>

***
<a name="getEndColumn"></a>
# getEndColumn
getEndColumn(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get token end column number.

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getEndColumn&unscoped_q=getEndColumn">[search for examples]</a>

***
<a name="getEndLine"></a>
# getEndLine
getEndLine(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Get token end line number.

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getEndLine&unscoped_q=getEndLine">[search for examples]</a>

***
<a name="getLine"></a>
# getLine
getLine(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getLine&unscoped_q=getLine">[search for examples]</a>

***
<a name="readChar"></a>
# readChar
readChar(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a>

Read a character.

### Returns:
char


<a href="https://github.com/autoplot/dev/search?q=readChar&unscoped_q=readChar">[search for examples]</a>

