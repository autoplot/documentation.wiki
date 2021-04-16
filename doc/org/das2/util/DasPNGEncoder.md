# org.das2.util.DasPNGEncoder
DasPNGEncoder( )
Creates a new instance of DasPNGEncoder

***
<a name="addText"></a>
# addText
addText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> keyword, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> content ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Adds a tEXT chunk with the specified keyword and content.

### Parameters:
keyword - the specified keyword
<br>content - the content for the tEXT chunk

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addText&unscoped_q=addText">[search for examples]</a>

***
<a name="removeAllText"></a>
# removeAllText
removeAllText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> keyword ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes all tEXT chunk with the specified keyword

### Parameters:
keyword - the specified keyword.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeAllText&unscoped_q=removeAllText">[search for examples]</a>

***
<a name="removeText"></a>
# removeText
removeText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> keyword, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> content ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Removes the tEXT chunk with the specified keyword and content.

### Parameters:
keyword - the specified keyword
<br>content - the specified content to be removed

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeText&unscoped_q=removeText">[search for examples]</a>

***
<a name="setGamma"></a>
# setGamma
setGamma( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> gamma ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
gamma - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setGamma&unscoped_q=setGamma">[search for examples]</a>

***
<a name="write"></a>
# write
write( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
image - a BufferedImage
<br>out - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=write&unscoped_q=write">[search for examples]</a>

