# org.das2.qds.util.dd.SimpleExpTokenManagerToken Manager.
SimpleExpTokenManager( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/dd/SimpleCharStream.html">org.das2.qds.util.dd.SimpleCharStream</a> stream )
Constructor.

SimpleExpTokenManager( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/dd/SimpleCharStream.html">org.das2.qds.util.dd.SimpleCharStream</a> stream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lexState )
Constructor.

***
<a name="debugStream"></a>
# debugStream

Debug output.

***
<a name="jjstrLiteralImages"></a>
# jjstrLiteralImages

Token literal values.

***
<a name="lexStateNames"></a>
# lexStateNames

Lexer state names.

***
<a name="ReInit"></a>
# ReInit
ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/dd/SimpleCharStream.html">org.das2.qds.util.dd.SimpleCharStream</a> stream ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Reinitialise parser.

### Parameters:
stream - a SimpleCharStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=ReInit&unscoped_q=ReInit">[search for examples]</a>

ReInit( <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/dd/SimpleCharStream.html">org.das2.qds.util.dd.SimpleCharStream</a> stream, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lexState ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="SwitchTo"></a>
# SwitchTo
SwitchTo( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> lexState ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Switch to specified lex state.

### Parameters:
lexState - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=SwitchTo&unscoped_q=SwitchTo">[search for examples]</a>

***
<a name="getNextToken"></a>
# getNextToken
getNextToken(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/qds/util/dd/Token.html">org.das2.qds.util.dd.Token</a>

Get the next Token.

### Returns:
org.das2.qds.util.dd.Token


<a href="https://github.com/autoplot/dev/search?q=getNextToken&unscoped_q=getNextToken">[search for examples]</a>

***
<a name="setDebugStream"></a>
# setDebugStream
setDebugStream( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/PrintStream.html">java.io.PrintStream</a> ds ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Set debug output.

### Parameters:
ds - a PrintStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setDebugStream&unscoped_q=setDebugStream">[search for examples]</a>

