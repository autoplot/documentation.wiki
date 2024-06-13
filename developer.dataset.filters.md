Purpose: Define interface for dataset filter extensions for QDataSet,
Autoplot, and TSDS. The goal is to have an interface that allows for the
definition of high and low level data operators. High level operators
use timetags and other metadata. Low level operators simply work on the
data in an array.

Audience: Autoplot power users and TSDS server team, TSDS power users.

# Definition of a filter

## Zero-parameter filter

Dataset piped through a filter yields another dataset.

`&nbsp;DataSet&nbsp;|&nbsp;Filter&nbsp;-&gt;&nbsp;DataSet`

This example removes spikes using median-of-three filter:

`&nbsp;DensityDS&nbsp;|&nbsp;median3&nbsp;-&gt;&nbsp;cleanDensityDS&nbsp;`

## One-parameter filter

Dataset piped through a filter yields another dataset. The filter itself
takes a parameter, in parenthesis:

`&nbsp;DataSet&nbsp;|&nbsp;Filter(param)&nbsp;-&gt;&nbsp;DataSet`

Here we smooth the data by running a 5-element boxcar average over the
data:

`&nbsp;DensityDS&nbsp;|&nbsp;boxcar(5)&nbsp;-&gt;&nbsp;SmoothDensityDS`

## Streamable filter

A streaming filter is one where the processing is done locally on the
dataset, and the entire dataset needn't be accessible. The boxcar
filter,

`&nbsp;DensityDS&nbsp;|&nbsp;boxcar(5)&nbsp;-&gt;&nbsp;SmoothDensityDS`

is streaming because once the boxcar calculation for point i is
complete, we needn't access point i-2 again.

## Non-Streamable filter

A non-streaming filter is one where all of the input data must be
available before processing can be performed. For example the fft
filter,

`&nbsp;WaveformDS&nbsp;|&nbsp;fft&nbsp;&gt;&nbsp;FFTResultDS`

is non-streamable.

## Filters cannot have datasets as parameters

No. When multiple datasets are to be processed, for example with cross
correllation, the two datasets should be bundled (QDataSet parlance,
aggregated in NetCDF) into one dataset that is the argument:

`&nbsp;DS=&nbsp;bundle(&nbsp;Density1,&nbsp;Density2&nbsp;)`  
`&nbsp;DS&nbsp;|&nbsp;innerProduct&nbsp;&gt;&nbsp;Rho`

(Note Rho is a rank zero dataset.)

## Filters can change data structure

Filters can change data structure, for example changing rank in
QDataSet. In the above example, the bundle of rank 1 datasets is input,
and the rank zero Rho is output.

## Filter rank

A filter's rank is the rank, or number of dimensions, of its input. The
canonical filter has rank 1 and returns a rank 1 dataset. When the
output dataset rank is less than the input, then this is a
"rank-reducing" filter. When the dataset rank is the same, then it is a
"rank-preserving" filter.

## Filter rank promotion

Any filter's rank can be promoted to handle higher-rank datasets. For
example, the rank 1 filter fft can be used to handle a rank 2 input
(double\[\]\[\], an array of arrays) by applying the filter to each of
its rank 1 double array elements.

# Implementation API

We specify the API with a Java interface. The goal is to allow for
filter specification in Java and Python. High-level filters should be
created using low-level filters when possible.

## Arrays

Filters can be defined using Java double arrays. This may seem verbose,
and we would like for the canonical double\[\] in, double\[\] out to be
easy to define. Note that if the output is rank zero, then a one-element
double array is returned and outputRank() should return 0.

`&nbsp;interface&nbsp;ArrayFilter&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;name();&nbsp;&nbsp;&nbsp;//&nbsp;Java&nbsp;identifier:&nbsp;[a-z,A-Z,_][a-z,A-Z,0-9,_]*`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;label();&nbsp;&nbsp;//&nbsp;Human&nbsp;consumable&nbsp;label&nbsp;for&nbsp;the&nbsp;filter,&nbsp;often&nbsp;the&nbsp;same&nbsp;as&nbsp;name()`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;title();&nbsp;&nbsp;//&nbsp;One-line&nbsp;description&nbsp;of&nbsp;the&nbsp;filter`  
`&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;rank();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;number&nbsp;of&nbsp;dimensions&nbsp;of&nbsp;the&nbsp;input.`  
`&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;outputRank();&nbsp;&nbsp;//&nbsp;number&nbsp;of&nbsp;dimensions&nbsp;(0..4)&nbsp;of&nbsp;the&nbsp;result`  
`&nbsp;&nbsp;&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[]&nbsp;in,&nbsp;...&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[][]&nbsp;in,&nbsp;...&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[][][]&nbsp;in,&nbsp;...&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[][][][]&nbsp;in,&nbsp;...&nbsp;);`  
`&nbsp;}`

An abstract class is used so that just two methods need to be defined:

`&nbsp;class&nbsp;NoOp&nbsp;extends&nbsp;AbstractFilter&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[]&nbsp;in&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;in;`  
`&nbsp;&nbsp;&nbsp;&nbsp;}`  
`&nbsp;}`

In AbstractFilter:

  - name() returns the name of the class, without the package name.
  - label() returns name().
  - title() returns label().
  - rank() returns 1.
  - outputRank() returns rank();
  - each doFilter() implementation throws IllegalArgumentException, and
    rank() defines which must be defined.

## QDataSets

Syntax is more concise when using QDataSet:

`&nbsp;interface&nbsp;QDataSetFilter&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;name();&nbsp;&nbsp;&nbsp;//&nbsp;Java&nbsp;identifier:&nbsp;[a-z,A-Z,_][a-z,A-Z,0-9,_]*`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;label();&nbsp;&nbsp;//&nbsp;Human&nbsp;consumable&nbsp;label&nbsp;for&nbsp;the&nbsp;filter,&nbsp;often&nbsp;the&nbsp;same&nbsp;as&nbsp;name()`  
`&nbsp;&nbsp;&nbsp;&nbsp;String&nbsp;title();&nbsp;&nbsp;//&nbsp;One-line&nbsp;description&nbsp;of&nbsp;the&nbsp;filter`  
`&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;rank();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;number&nbsp;of&nbsp;dimensions&nbsp;of&nbsp;the&nbsp;input`  
`&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;outputFilter();&nbsp;&nbsp;//&nbsp;number&nbsp;of&nbsp;dimensions&nbsp;(0..4)&nbsp;of&nbsp;the&nbsp;result`  
`&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;doFilter(&nbsp;QDataSet&nbsp;in&nbsp;);`  
`&nbsp;}`

## Python

We wish to provide a language for defining filters that is as efficient
as possible.

`&nbsp;class&nbsp;accum:`  
`&nbsp;&nbsp;&nbsp;&nbsp;def&nbsp;doFilter(&nbsp;self,&nbsp;a&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result=&nbsp;zeros(len(a))`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result[0]=&nbsp;a[0]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;i&nbsp;in&nbsp;range(1,len(a)):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result[i]=&nbsp;result[i-1]+a[i]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;result`

# Examples

## Java using double arrays

median3 filter. Not for use, unverified\!

`public&nbsp;class&nbsp;Median3&nbsp;extends&nbsp;AbstractFilter&nbsp;{`  
`&nbsp;&nbsp;double&nbsp;median3(&nbsp;double&nbsp;a1,&nbsp;double&nbsp;a2,&nbsp;double&nbsp;a3&nbsp;);&nbsp;&nbsp;//&nbsp;implementation&nbsp;removed&nbsp;for&nbsp;brevity`  
`&nbsp;&nbsp;Object&nbsp;doFilter(&nbsp;double[]&nbsp;in&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;t1=&nbsp;in[1];`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double&nbsp;t2=&nbsp;in[2];&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;not&nbsp;verified,&nbsp;do&nbsp;not&nbsp;use`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double[]&nbsp;result=&nbsp;new&nbsp;double[in.length];`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;(&nbsp;int&nbsp;i=0;&nbsp;i&lt;in.length;&nbsp;i++&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result[i]=&nbsp;median3(&nbsp;t1,t2,in[i]&nbsp;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t1=&nbsp;t2;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t2=&nbsp;in[i];`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;result;`  
`&nbsp;&nbsp;}`  
`}`

## Python with double array

`class&nbsp;Median3(AbstractFilter):&nbsp;`  
`&nbsp;&nbsp;&nbsp;def&nbsp;doFilter(&nbsp;in&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t1=&nbsp;in[1]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t2=&nbsp;in[2]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n=&nbsp;len(in)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result=&nbsp;zeros(n)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;i&nbsp;in&nbsp;range(n):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result[i]=&nbsp;median3(&nbsp;t1,t2,in[i]&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(t1,t2)=&nbsp;(t2,in[i])`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;result&nbsp;&nbsp;&nbsp;`

## Python with QDataSet (note it's very similar to the array code)

`class&nbsp;Median3(AbstractFilter):&nbsp;`  
`&nbsp;&nbsp;&nbsp;def&nbsp;doFilter(&nbsp;in&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t1=&nbsp;in[1]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t2=&nbsp;in[2]`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n=&nbsp;len(in)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result=&nbsp;zeros(n)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;i&nbsp;in&nbsp;range(n):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result[i]=&nbsp;median3(&nbsp;t1,t2,in[i]&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(t1,t2)=&nbsp;(t2,in[i])`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;result`

# Use Cases

## Autoplot URIs

[http://www.autoplot.org/data/noisy.cdf?BGM|median3](http://www.autoplot.org/data/noisy.cdf?BGM%7Cmedian3)

\== TSDS Data Requests =

