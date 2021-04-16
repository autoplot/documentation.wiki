# org.das2.util.DasMath
DasMath( )
Creates a new instance of DasMath

***
<a name="biggerOf"></a>
# biggerOf
biggerOf( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x1, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x1 - a double
<br>x2 - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=biggerOf&unscoped_q=biggerOf">[search for examples]</a>

***
<a name="exp10"></a>
# exp10
exp10( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=exp10&unscoped_q=exp10">[search for examples]</a>

exp10( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="findex"></a>
# findex
findex( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> datax, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Returns the "floating point indeces" of x within array datax.
 A floating point index (or "findex") indicates the indeces
 of the points that bracket and the weights of each bracketing
 point to use.  A findex of 4.5 indicates that x is half-way
 between index 4 and 5, so equal weights should be used.
 floor( findex ) is the "left" bracket, ceil(findex) is the
 "right" bracket, and fp( findex ) is the weight for the
 right bracket.  See interpolate for an example of its use.

### Parameters:
datax - a double[]
<br>x - a double[]

### Returns:
double[]


<a href="https://github.com/autoplot/dev/search?q=findex&unscoped_q=findex">[search for examples]</a>

findex( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> datax, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> guess ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="gcd"></a>
# gcd
gcd( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> error ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
A - a double[]
<br>error - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=gcd&unscoped_q=gcd">[search for examples]</a>

***
<a name="interpolate"></a>
# interpolate
interpolate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> datay, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> findex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

Interpolate just one point

### Parameters:
datay - a double[]
<br>findex - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=interpolate&unscoped_q=interpolate">[search for examples]</a>

interpolate( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> datay, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> findex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
***
<a name="log10"></a>
# log10
log10( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=log10&unscoped_q=log10">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="max"></a>
# max
max( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the maximum of the list

### Parameters:
A - the list

### Returns:
the maximum of the list

<a href="https://github.com/autoplot/dev/search?q=max&unscoped_q=max">[search for examples]</a>

***
<a name="mean"></a>
# mean
mean( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the mean of the list. The first element's magnitude is
 removed from each accumulated value so that items with large offset 
 values (for example times) can be averaged.  There is no checking
 for NaNs or fill values.

### Parameters:
A - a double[]

### Returns:
the mean of the list.

<a href="https://github.com/autoplot/dev/search?q=mean&unscoped_q=mean">[search for examples]</a>

***
<a name="median"></a>
# median
median( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the median of the list length N, which is the value at index N/2 of 
 the sorted list.  This does not return the average for even-length lists.
 and there is no checking for NaNs or fill values.

### Parameters:
A - a double[]

### Returns:
the median of the list

<a href="https://github.com/autoplot/dev/search?q=median&unscoped_q=median">[search for examples]</a>

***
<a name="min"></a>
# min
min( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return the minimum of the list

### Parameters:
A - the list

### Returns:
the minimum of the list

<a href="https://github.com/autoplot/dev/search?q=min&unscoped_q=min">[search for examples]</a>

***
<a name="modp"></a>
# modp
modp( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

just like modulo (%) function, but negative numbers return positive phase.

### Parameters:
x - a double
<br>t - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=modp&unscoped_q=modp">[search for examples]</a>

modp( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="roundNFractionalDigits"></a>
# roundNFractionalDigits
roundNFractionalDigits( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x - a double
<br>n - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=roundNFractionalDigits&unscoped_q=roundNFractionalDigits">[search for examples]</a>

***
<a name="roundNSignificantDigits"></a>
# roundNSignificantDigits
roundNSignificantDigits( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x - a double
<br>n - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=roundNSignificantDigits&unscoped_q=roundNSignificantDigits">[search for examples]</a>

***
<a name="sort"></a>
# sort
sort( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> A ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>

return a sorted version of the array.  The original array is not
 modified.

### Parameters:
A - a double[]

### Returns:
return a sorted version of the array.

<a href="https://github.com/autoplot/dev/search?q=sort&unscoped_q=sort">[search for examples]</a>

***
<a name="tanh"></a>
# tanh
tanh( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> x ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
x - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=tanh&unscoped_q=tanh">[search for examples]</a>

