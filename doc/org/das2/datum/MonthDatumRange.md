# org.das2.datum.MonthDatumRangeDatumRange implementation that preserves month and year boundaries in the next() and previous() implementations.  For example,
<blockquote><pre>
   dr= MonthDatumRange( [ 1999, 01, 01, 00, 00, 00, 0 ], [ 1999, 02, 01, 00, 00, 00, 0 ] )
   dr.toString() &rarr; "Jan 1999"
   dr= dr.next()
   dr.toString() &rarr; "Feb 1999"  ; a normal datumRange would simply advance 31 days.
</pre></blockquote>
MonthDatumRange( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u )
create the MonthDatumRange with the decomposed times.

MonthDatumRange( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end )
create the MonthDatumRange with the decomposed times.

***
<a name="convertTo"></a>
# convertTo
convertTo( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/Units.html">Units</a> u ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Parameters:
u - a Units

### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=convertTo&unscoped_q=convertTo">[search for examples]</a>

***
<a name="equals"></a>
# equals
equals( Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
o - a Object

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=equals&unscoped_q=equals">[search for examples]</a>

***
<a name="hashCode"></a>
# hashCode
hashCode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=hashCode&unscoped_q=hashCode">[search for examples]</a>

***
<a name="next"></a>
# next
next(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=next&unscoped_q=next">[search for examples]</a>

***
<a name="previous"></a>
# previous
previous(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/datum/DatumRange.html">DatumRange</a>



### Returns:
org.das2.datum.DatumRange


<a href="https://github.com/autoplot/dev/search?q=previous&unscoped_q=previous">[search for examples]</a>

