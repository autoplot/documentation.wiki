# org.das2.math.PoissonDistributionClass for generating numbers from a Poisson distribution.
PoissonDistribution( )


***
<a name="poisson"></a>
# poisson
poisson( <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> L, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Random.html">java.util.Random</a> random ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

This function generates a random variate with the poisson distribution.

 Uses inversion by chop-down method for L &lt; 17, and ratio-of-uniforms
 method for L &ge; 17.

 For L &lt; 1.E-6 numerical inaccuracy is avoided by direct calculation.
 For L &gt; 2E9 too big--throws IllegalArgumentException

### Parameters:
L - a double
<br>random - a Random

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>


<a href="https://github.com/autoplot/dev/search?q=poisson&unscoped_q=poisson">[search for examples]</a>

