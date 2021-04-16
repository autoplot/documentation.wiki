# org.das2.qds.AbstractQFunctionAbstract class implements values and exampleOutput based on
 value and exampleInput.
AbstractQFunction( )


***
<a name="exampleInput"></a>
# exampleInput
exampleInput(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=exampleInput&unscoped_q=exampleInput">[search for examples]</a>

***
<a name="exampleOutput"></a>
# exampleOutput
exampleOutput(  ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

this simply calls  value( exampleInput() ).

### Returns:
a <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>


<a href="https://github.com/autoplot/dev/search?q=exampleOutput&unscoped_q=exampleOutput">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> parm ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>



### Parameters:
parm - a QDataSet

### Returns:
org.das2.qds.QDataSet


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

***
<a name="values"></a>
# values
values( <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a> vs ) &rarr; <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/qds/QDataSet.html">QDataSet</a>

calculate the values by calling the  value function for
 each element of  vs.  A check is made for each call to the  value
 function that a dataset with the same rank and length is returned.

### Parameters:
vs - rank N+1 set of values, where {@code exampleInput} returns rank N.

### Returns:
rank M+1 set of values, where {@code value} returns rank M.

<a href="https://github.com/autoplot/dev/search?q=values&unscoped_q=values">[search for examples]</a>

