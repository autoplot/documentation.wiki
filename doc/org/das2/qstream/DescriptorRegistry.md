# org.das2.qstream.DescriptorRegistryRegistry for XML elements that appear on QStreams.  The tag name is used
 to register the element.
DescriptorRegistry( )


***
<a name="get"></a>
# get
get( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/DescriptorFactory.html">org.das2.qstream.DescriptorFactory</a>

look up the factory used for the tag name

### Parameters:
s - the tag name

### Returns:
the factory

<a href="https://github.com/autoplot/dev/search?q=get&unscoped_q=get">[search for examples]</a>

***
<a name="register"></a>
# register
register( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qstream/DescriptorFactory.html">org.das2.qstream.DescriptorFactory</a> factory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

register the factory used for the tag name.

### Parameters:
s - the tag name
<br>factory - the factory

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=register&unscoped_q=register">[search for examples]</a>

