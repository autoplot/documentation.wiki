# org.autoplot.imagedatasource.ImageDataSetAdapt a BufferedImage to a rank 2 or rank 3 QDataSet, using
 ColorOp to extract red, green, or blue channels.  When mask
 is null and op is null, then a rank 3 dataset [w,h,3] is returned, 
 a bundle of red, green, blue channels.
ImageDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image )
create a dataset from the image,
 returning a rank 3 dataset ds[w,h,3].

ImageDataSet( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/image/BufferedImage.html">java.awt.image.BufferedImage</a> image, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Color.html">java.awt.Color</a> mask, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/imagedatasource/ImageDataSet/ColorOp.html">org.autoplot.imagedatasource.ImageDataSet.ColorOp</a> op )
create a dataset from the image.  When mask and op are null,
 then a rank 3 dataset ds[w,h,3] is returned.

***
<a name="length"></a>
# length
length(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=length&unscoped_q=length">[search for examples]</a>

length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
length( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> j ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="rank"></a>
# rank
rank(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=rank&unscoped_q=rank">[search for examples]</a>

***
<a name="value"></a>
# value
value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a>



### Parameters:
i0 - a int
<br>i1 - a int

### Returns:
double


<a href="https://github.com/autoplot/dev/search?q=value&unscoped_q=value">[search for examples]</a>

value( <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i0, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i1, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> i2 ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/double.html">double</a><br>
