# org.autoplot.util.MigratePreferenceThis allows a legacy preference to be used alongside a new preference,
 keeping the users preferences.
MigratePreference( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/Preferences.html">java.util.prefs.Preferences</a> p1, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/Preferences.html">java.util.prefs.Preferences</a> p2 )
create a new where preferences are first read from p1 and if not found 
 there the data is read from from p2 (and if not found there then the
 default is used.  When writing a preference, a copy is made to both
 p1 and p2.

***
<a name="absolutePath"></a>
# absolutePath
absolutePath(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=absolutePath&unscoped_q=absolutePath">[search for examples]</a>

***
<a name="addNodeChangeListener"></a>
# addNodeChangeListener
addNodeChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/NodeChangeListener.html">java.util.prefs.NodeChangeListener</a> ncl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ncl - a NodeChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addNodeChangeListener&unscoped_q=addNodeChangeListener">[search for examples]</a>

***
<a name="addPreferenceChangeListener"></a>
# addPreferenceChangeListener
addPreferenceChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/PreferenceChangeListener.html">java.util.prefs.PreferenceChangeListener</a> pcl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pcl - a PreferenceChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=addPreferenceChangeListener&unscoped_q=addPreferenceChangeListener">[search for examples]</a>

***
<a name="childrenNames"></a>
# childrenNames
childrenNames(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=childrenNames&unscoped_q=childrenNames">[search for examples]</a>

***
<a name="clear"></a>
# clear
clear(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=clear&unscoped_q=clear">[search for examples]</a>

***
<a name="exportNode"></a>
# exportNode
exportNode( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> os ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
os - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=exportNode&unscoped_q=exportNode">[search for examples]</a>

***
<a name="exportSubtree"></a>
# exportSubtree
exportSubtree( <a href="https://docs.oracle.com/javase/9/docs/api/java/io/OutputStream.html">java.io.OutputStream</a> os ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
os - a OutputStream

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=exportSubtree&unscoped_q=exportSubtree">[search for examples]</a>

***
<a name="flush"></a>
# flush
flush(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=flush&unscoped_q=flush">[search for examples]</a>

***
<a name="get"></a>
# get
get( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
key - a String
<br>def - a String

### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=get&unscoped_q=get">[search for examples]</a>

***
<a name="getBoolean"></a>
# getBoolean
getBoolean( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
key - a String
<br>def - a boolean

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=getBoolean&unscoped_q=getBoolean">[search for examples]</a>

***
<a name="getByteArray"></a>
# getByteArray
getByteArray( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a>



### Parameters:
key - a String
<br>def - a byte[]

### Returns:
byte[]


<a href="https://github.com/autoplot/dev/search?q=getByteArray&unscoped_q=getByteArray">[search for examples]</a>

***
<a name="getDouble"></a>
# getDouble
getDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
key - a String
<br>def - a double

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=getDouble&unscoped_q=getDouble">[search for examples]</a>

***
<a name="getFloat"></a>
# getFloat
getFloat( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a>



### Parameters:
key - a String
<br>def - a float

### Returns:
float


<a href="https://github.com/autoplot/dev/search?q=getFloat&unscoped_q=getFloat">[search for examples]</a>

***
<a name="getInt"></a>
# getInt
getInt( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
key - a String
<br>def - a int

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getInt&unscoped_q=getInt">[search for examples]</a>

***
<a name="getLong"></a>
# getLong
getLong( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> def ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a>



### Parameters:
key - a String
<br>def - a long

### Returns:
long


<a href="https://github.com/autoplot/dev/search?q=getLong&unscoped_q=getLong">[search for examples]</a>

***
<a name="isUserNode"></a>
# isUserNode
isUserNode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isUserNode&unscoped_q=isUserNode">[search for examples]</a>

***
<a name="keys"></a>
# keys
keys(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=keys&unscoped_q=keys">[search for examples]</a>

***
<a name="name"></a>
# name
name(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=name&unscoped_q=name">[search for examples]</a>

***
<a name="node"></a>
# node
node( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pathName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/Preferences.html">java.util.prefs.Preferences</a>



### Parameters:
pathName - a String

### Returns:
java.util.prefs.Preferences


<a href="https://github.com/autoplot/dev/search?q=node&unscoped_q=node">[search for examples]</a>

***
<a name="nodeExists"></a>
# nodeExists
nodeExists( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> pathName ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
pathName - a String

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=nodeExists&unscoped_q=nodeExists">[search for examples]</a>

***
<a name="parent"></a>
# parent
parent(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/Preferences.html">java.util.prefs.Preferences</a>



### Returns:
java.util.prefs.Preferences


<a href="https://github.com/autoplot/dev/search?q=parent&unscoped_q=parent">[search for examples]</a>

***
<a name="put"></a>
# put
put( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=put&unscoped_q=put">[search for examples]</a>

***
<a name="putBoolean"></a>
# putBoolean
putBoolean( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putBoolean&unscoped_q=putBoolean">[search for examples]</a>

***
<a name="putByteArray"></a>
# putByteArray
putByteArray( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/byte.html">byte</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a byte[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putByteArray&unscoped_q=putByteArray">[search for examples]</a>

***
<a name="putDouble"></a>
# putDouble
putDouble( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a double

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putDouble&unscoped_q=putDouble">[search for examples]</a>

***
<a name="putFloat"></a>
# putFloat
putFloat( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/float.html">float</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a float

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putFloat&unscoped_q=putFloat">[search for examples]</a>

***
<a name="putInt"></a>
# putInt
putInt( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a int

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putInt&unscoped_q=putInt">[search for examples]</a>

***
<a name="putLong"></a>
# putLong
putLong( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key, <a href="https://docs.oracle.com/javase/9/docs/api/long.html">long</a> value ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String
<br>value - a long

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=putLong&unscoped_q=putLong">[search for examples]</a>

***
<a name="remove"></a>
# remove
remove( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> key ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
key - a String

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=remove&unscoped_q=remove">[search for examples]</a>

***
<a name="removeNode"></a>
# removeNode
removeNode(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeNode&unscoped_q=removeNode">[search for examples]</a>

***
<a name="removeNodeChangeListener"></a>
# removeNodeChangeListener
removeNodeChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/NodeChangeListener.html">java.util.prefs.NodeChangeListener</a> ncl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
ncl - a NodeChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removeNodeChangeListener&unscoped_q=removeNodeChangeListener">[search for examples]</a>

***
<a name="removePreferenceChangeListener"></a>
# removePreferenceChangeListener
removePreferenceChangeListener( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/prefs/PreferenceChangeListener.html">java.util.prefs.PreferenceChangeListener</a> pcl ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
pcl - a PreferenceChangeListener

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=removePreferenceChangeListener&unscoped_q=removePreferenceChangeListener">[search for examples]</a>

***
<a name="sync"></a>
# sync
sync(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=sync&unscoped_q=sync">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

