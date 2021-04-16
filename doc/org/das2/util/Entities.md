# org.das2.util.Entities
Entities( )


***
<a name="decode"></a>
# decode
decode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> entity ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

decode one entity.

### Parameters:
entity - like &amp;rho;

### Returns:
string with unicode like "&rho;"

<a href="https://github.com/autoplot/dev/search?q=decode&unscoped_q=decode">[search for examples]</a>

***
<a name="decodeEntities"></a>
# decodeEntities
decodeEntities( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> str ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

utility method for decoding entities like &amp;rho; into unicode.
 Malformed entities (like &#03B1; instead of &#x03B1;) are formatted as "???"

### Parameters:
str - string e.g. "&rho; degrees"

### Returns:
string with unicode characters for entities.

<a href="https://github.com/autoplot/dev/search?q=decodeEntities&unscoped_q=decodeEntities">[search for examples]</a>

***
<a name="encode"></a>
# encode
encode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

encode one entity.

### Parameters:
s - string with unicode like "&rho;"

### Returns:
like &amp;rho;

<a href="https://github.com/autoplot/dev/search?q=encode&unscoped_q=encode">[search for examples]</a>

