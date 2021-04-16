# org.autoplot.state.DatumRangePersistenceDelegate
DatumRangePersistenceDelegate( )


***
<a name="newDatumRange"></a>
# newDatumRange
newDatumRange( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> min, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> max, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> units ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Parameters:
min - a double
<br>max - a double
<br>units - a String

### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=newDatumRange&unscoped_q=newDatumRange">[search for examples]</a>

***
<a name="newTimeRange"></a>
# newTimeRange
newTimeRange( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> stimeRange ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>

create a time DatumRange from the string.  Since persistent file may be
 hacked by humans, check for parse exceptions.

### Parameters:
stimeRange - a String

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>


<a href="https://github.com/autoplot/dev/search?q=newTimeRange&unscoped_q=newTimeRange">[search for examples]</a>

***
<a name="writeObject"></a>
# writeObject
writeObject( Object oldInstance, <a href="https://docs.oracle.com/javase/9/docs/api/java/beans/Encoder.html">java.beans.Encoder</a> out ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
oldInstance - a Object
<br>out - a Encoder

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeObject&unscoped_q=writeObject">[search for examples]</a>

