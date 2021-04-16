# org.das2.datum.RationalNumberrepresent a rational number
RationalNumber( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> d )
create a rationalNumber that is very close to d.

RationalNumber( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> exp )
create a rationalNumber with n * 10^exp

RationalNumber( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> n )
create a rationalNumber with n * 10^exp

RationalNumber( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n )
create a rationalNumber with n * 10^exp

RationalNumber( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> d )
create a new rational number with numerator n and denominator d. The
 result will be n/d*10^0

***
<a name="divide"></a>
# divide
divide( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a> number ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>

divide by the number.

### Parameters:
number - a RationalNumber

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>


<a href="https://github.com/autoplot/dev/search?q=divide&unscoped_q=divide">[search for examples]</a>

***
<a name="doubleValue"></a>
# doubleValue
doubleValue(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return a close representation using double.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>


<a href="https://github.com/autoplot/dev/search?q=doubleValue&unscoped_q=doubleValue">[search for examples]</a>

***
<a name="isOne"></a>
# isOne
isOne(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the number is 1.

### Returns:
true if the number is 1.

<a href="https://github.com/autoplot/dev/search?q=isOne&unscoped_q=isOne">[search for examples]</a>

***
<a name="isZero"></a>
# isZero
isZero(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

return true if the number is 0.

### Returns:
true if the number is 0.

<a href="https://github.com/autoplot/dev/search?q=isZero&unscoped_q=isZero">[search for examples]</a>

***
<a name="multiply"></a>
# multiply
multiply( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a> number ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>

multiply by the number

### Parameters:
number - a RationalNumber

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>


<a href="https://github.com/autoplot/dev/search?q=multiply&unscoped_q=multiply">[search for examples]</a>

***
<a name="parse"></a>
# parse
parse( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> s ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>

parse the string to get the RationalNumber. This simply calls
 Double.parseDouble, but a future implementation could do a better job of
 this.

### Parameters:
s - the string.

### Returns:
the RationalNumber

<a href="https://github.com/autoplot/dev/search?q=parse&unscoped_q=parse">[search for examples]</a>

***
<a name="pow"></a>
# pow
pow( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/Ratio.html">org.das2.datum.Ratio</a> r ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>



### Parameters:
r - a Ratio

### Returns:
org.das2.datum.RationalNumber


<a href="https://github.com/autoplot/dev/search?q=pow&unscoped_q=pow">[search for examples]</a>

***
<a name="sqrt"></a>
# sqrt
sqrt(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>

returns the sqrt of the number, e.g. 4 * 10^

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/datum/RationalNumber.html">org.das2.datum.RationalNumber</a>


<a href="https://github.com/autoplot/dev/search?q=sqrt&unscoped_q=sqrt">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

