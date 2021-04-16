# org.das2.jythoncompletion.nbadapt.CharSequenceUtilitiesUtility methods related to character sequences.
***
<a name="append"></a>
# append
append( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuffer.html">java.lang.StringBuffer</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Append character sequence to the given string buffer.
 <br/>
 This method is no longer needed in JDK 1.5 where the implementation
 does not create an extra java.lang.String instance.

### Parameters:
sb - a StringBuffer
<br>text - a CharSequence

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=append&unscoped_q=append">[search for examples]</a>

append( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuffer.html">java.lang.StringBuffer</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
***
<a name="checkIndexNonNegative"></a>
# checkIndexNonNegative
checkIndexNonNegative( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Ensure that the given index is &gt;=0 and lower than the given length.

### Parameters:
index - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkIndexNonNegative&unscoped_q=checkIndexNonNegative">[search for examples]</a>

***
<a name="checkIndexValid"></a>
# checkIndexValid
checkIndexValid( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> index, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> length ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Ensure that the given index is &gt;=0 and lower than the given length.

### Parameters:
index - a int
<br>length - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkIndexValid&unscoped_q=checkIndexValid">[search for examples]</a>

***
<a name="checkIndexesValid"></a>
# checkIndexesValid
checkIndexesValid( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Ensure that the given start and end parameters are valid indices
 of the given text.

### Parameters:
text - a CharSequence
<br>start - a int
<br>end - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=checkIndexesValid&unscoped_q=checkIndexesValid">[search for examples]</a>

***
<a name="debugChar"></a>
# debugChar
debugChar( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuffer.html">java.lang.StringBuffer</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a> ch ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Append the character description to the given string buffer
 translating the special characters (and '\') into escape sequences.

### Parameters:
sb - non-null string buffer to append to.
<br>ch - character to be debugged.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=debugChar&unscoped_q=debugChar">[search for examples]</a>

debugChar( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuilder.html">java.lang.StringBuilder</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a> ch ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
debugChar( <a href="https://docs.oracle.com/javase/9/docs/api/char.html">char</a> ch ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="debugText"></a>
# debugText
debugText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuffer.html">java.lang.StringBuffer</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Append the text description to the given string buffer
 translating the special characters (and '\') into escape sequences.

### Parameters:
sb - non-null string buffer to append to.
<br>text - non-null text to be debugged.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=debugText&unscoped_q=debugText">[search for examples]</a>

debugText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/StringBuilder.html">java.lang.StringBuilder</a> sb, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a><br>
debugText( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="endsWith"></a>
# endsWith
endsWith( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> suffix ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Implementation of {@link String#endsWith(String)} for character sequences.

### Parameters:
text - a CharSequence
<br>suffix - a CharSequence

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=endsWith&unscoped_q=endsWith">[search for examples]</a>

***
<a name="equals"></a>
# equals
equals( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, Object o ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Compare character sequence to another object.
 The match is successful if the second object is a character sequence as well
 and both character sequences contain the same characters (or if both objects are null).

### Parameters:
text - character sequence being compared to the given object.
  It may be <code>null</code>.
<br>o - object to be compared to the character sequence.
  It may be <code>null</code>.

### Returns:
true if both parameters are null or both are non-null
  and they contain the same text.

<a href="https://github.com/autoplot/dev/search?q=equals&unscoped_q=equals">[search for examples]</a>

***
<a name="indexOf"></a>
# indexOf
indexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ch ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Implementation of {@link String#indexOf(int)} for character sequences.

### Parameters:
text - a CharSequence
<br>ch - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=indexOf&unscoped_q=indexOf">[search for examples]</a>

indexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ch, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fromIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
indexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> seq ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
indexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> seq, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fromIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="lastIndexOf"></a>
# lastIndexOf
lastIndexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> seq ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Implementation of {@link String#lastIndexOf(String)} for character sequences.

### Parameters:
text - a CharSequence
<br>seq - a CharSequence

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=lastIndexOf&unscoped_q=lastIndexOf">[search for examples]</a>

lastIndexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> seq, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fromIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
lastIndexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ch ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
lastIndexOf( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> ch, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> fromIndex ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="startsWith"></a>
# startsWith
startsWith( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> prefix ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Implementation of {@link String#startsWith(String)} for character sequences.

### Parameters:
text - a CharSequence
<br>prefix - a CharSequence

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=startsWith&unscoped_q=startsWith">[search for examples]</a>

***
<a name="stringLikeHashCode"></a>
# stringLikeHashCode
stringLikeHashCode( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

Compute {@link String}-like hashcode over given {@link CharSequence}.

### Parameters:
text - character sequence for which the hashcode is being computed.

### Returns:
hashcode of the given character sequence.

<a href="https://github.com/autoplot/dev/search?q=stringLikeHashCode&unscoped_q=stringLikeHashCode">[search for examples]</a>

***
<a name="textEquals"></a>
# textEquals
textEquals( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text1, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

Test whether whether the given character sequences
 represent the same text.
 <br>
 The match is successful if the contained characters
 of the two character sequences are the same.

### Parameters:
text1 - first character sequence being compared.
  It must not be <code>null</code>.
<br>text2 - second character sequence being compared.
  It must not be <code>null</code>.

### Returns:
true if both parameters are equal in String-like manner.

<a href="https://github.com/autoplot/dev/search?q=textEquals&unscoped_q=textEquals">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Create a string from the given character sequence by first creating
 a <code>StringBuilder</code> and appending the whole character sequence
 to it.
 <br>
 The method does not call <code>toString()</code> on the given character
 sequence.

### Parameters:
text - character sequence for which the <code>String</code> form
  should be created.

### Returns:
string representation of the character sequence.

<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

toString( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="trim"></a>
# trim
trim( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a> text ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/CharSequence.html">java.lang.CharSequence</a>

Implementation of {@link String#trim()} for character sequences.

### Parameters:
text - a CharSequence

### Returns:
java.lang.CharSequence


<a href="https://github.com/autoplot/dev/search?q=trim&unscoped_q=trim">[search for examples]</a>

