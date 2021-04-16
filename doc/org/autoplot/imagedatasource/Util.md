# org.autoplot.imagedatasource.Util
Util( )


***
<a name="parseGPSString"></a>
# parseGPSString
parseGPSString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

returns 45.50833333333333 from 45deg30'30", where the text "deg" is
    a placeholder for the unicode degree symbol (its not replicated
    here since non-ASCII characters choke some development tools)

### Parameters:
s - a GPS coordinate with degrees minutes and seconds

### Returns:
decimal version of string

<a href="https://github.com/autoplot/dev/search?q=parseGPSString&unscoped_q=parseGPSString">[search for examples]</a>

