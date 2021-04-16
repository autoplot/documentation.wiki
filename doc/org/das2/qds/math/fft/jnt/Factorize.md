# org.das2.qds.math.fft.jnt.FactorizeSupplies static methods for factoring integers needed by various FFT classes.
Factorize( )


***
<a name="factor"></a>
# factor
factor( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fromfactors ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Return the prime factors of n.
 The method first extracts any factors in fromfactors, in order (which 
 needn't actually be prime).  Remaining factors in increasing order follow.

### Parameters:
n - a int
<br>fromfactors - a int[]

### Returns:
int[]


<a href="https://github.com/autoplot/dev/search?q=factor&unscoped_q=factor">[search for examples]</a>

***
<a name="log2"></a>
# log2
log2( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> n ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Return the integer log, base 2, of n, or -1 if n is not an integral power of 2.

### Parameters:
n - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=log2&unscoped_q=log2">[search for examples]</a>

