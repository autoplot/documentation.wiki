Autoplot URIs have caused some controversy. There's not a clear
distinction between what part represents the file resource and what
represents the data source configuration. In fact, it's the data source
that makes this judgement, so clearly some file resources will not be
accessible when there are parameter name conflicts. This document tries
to formalize the URIs.

The fundamental goal of Autoplot is to allow access to existing data
resources. The dataset URI must:

  - identify the existing resource
  - identify the DataSource that can interpret the existing resource
  - minimally configure the DataSource to a point where the existing
    resource is useful, but also to where a physical parameter is
    extracted.

They also serve to identify datasets, so they must:

  - be complete, so they may be easily conveyed, such as in an email.
  - be readable by humans
  - be hackable by humans
  - be formed by humans with assistance (e.g. documentation, completion,
    or GUI editor)

See also <http://tsds.org/uri_templates>, which is used for aggregation,
and a copy of this is [uri\_templates](uri_templates "wikilink").

# URIs, not URLs

Calling them URIs fixes a lot of problems. To call them URLs implies
that a web browser should be able to handle them reasonably. Colloquial
URIs that look like URLs will be promoted into Autoplot URIs.

# Schema

All URIs are implicitly "vap", so

`&nbsp;/home/jbf/mydata.qds`

is translated to the explicit URI

`&nbsp;vap+qds:`&lt;file:///home/jbf/mydata.qds&gt;`.`

# Syntax

`&nbsp;vap[+`&lt;dataSourceID&gt;`:](http|https|ftp|file)://[`&lt;user&gt;`[:`&lt;password&gt;`]@]`&lt;auth&gt;`/`&lt;filepath&gt;`/`&lt;filename&gt;`[.`&lt;ext&gt;`][;`&lt;serverQueryParams&gt;`][?`&lt;dataSourceParams&gt;`][|`&lt;filter&gt;`]*`  
`&nbsp;\---&nbsp;data&nbsp;source&nbsp;---/\----------------------------------------file&nbsp;resource-------------------------------------------------/\----&nbsp;data&nbsp;source&nbsp;--/\--filters-/`  
`&nbsp;\---&nbsp;data&nbsp;source&nbsp;---/\----------------------------------------resource&nbsp;URI--------------------------------------------------/\----&nbsp;data&nbsp;source&nbsp;--/\--filters-/`  
  
`&nbsp;alternate&nbsp;being&nbsp;considered&nbsp;that&nbsp;uses&nbsp;hash&nbsp;(#)&nbsp;to&nbsp;delimit&nbsp;the&nbsp;server-side&nbsp;and&nbsp;client-side&nbsp;parts&nbsp;(no&nbsp;hash&nbsp;implies&nbsp;all&nbsp;client-side):`  
`&nbsp;vap[+`&lt;dataSourceID&gt;`:](http|https|ftp|file)://[`&lt;user&gt;`[:`&lt;password&gt;`]@]`&lt;auth&gt;`/`&lt;filepath&gt;`/`&lt;filename&gt;`[.`&lt;ext&gt;`][&amp;`&lt;serverQueryParams&gt;`][#`&lt;dataSourceParams&gt;`][|`&lt;filter&gt;`]*`  
`&nbsp;\---&nbsp;data&nbsp;source&nbsp;---/\----------------------------------------file&nbsp;resource-------------------------------------------------/\----&nbsp;data&nbsp;source&nbsp;--/\--filters-/`  
`&nbsp;vap[+`&lt;dataSourceID&gt;`:](http|https|ftp|file)://[`&lt;user&gt;`[:`&lt;password&gt;`]@]`&lt;auth&gt;`/`&lt;filepath&gt;`/`&lt;filename&gt;`[.`&lt;ext&gt;`][&amp;`&lt;dataSourceParams&gt;`][!`&lt;filter&gt;`]*`

Note when the file resource protocol is http or https, a semicolon is
used to delimit the server query params, and the last semicolon should
be replaced with a question mark "?" before forming the URL. This is not
implemented, and the file cache mechanism will need to be modified.

The URIs may not contain a file resource at all. This shows that
ultimately the DataSource must interpret the URI:

`&nbsp;vap+jbdc:mysql://192.168.0.203:3306/temperatures.sql?table=temperatures&amp;depend0=time&amp;temperature`

Sometimes the URI contains parameters that are used by the server and
the DataSource. Here, the both the OpenDAP server and the DataSource use
the parameter "Proton\_Density":

`&nbsp;`&lt;http://cdaweb.gsfc.nasa.gov/cgi-bin/opendap/nph-dods/istp_public/data/genesis/3dl2_gim/2003/genesis_3dl2_gim_20030501_v01.cdf.dds?Proton_Density&gt;

It is the data source that knows to pass on the parameter list to the
server.

## data source params

We the have conventional structure to the query part of the URI:

`&nbsp;?Density(10000:20000:1000)&amp;param1=value1&amp;param2=value2`

`&nbsp;data_source_params&nbsp;&nbsp;=&nbsp;&nbsp;[&nbsp;ds_name_subset&nbsp;]&nbsp;[&nbsp;&quot;&amp;&quot;&nbsp;param_name&nbsp;&quot;=&quot;&nbsp;param_value&nbsp;|&nbsp;switch_name&nbsp;]&nbsp;*`  
`&nbsp;ds_name_subset&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;identifier&nbsp;[&nbsp;&quot;(&quot;&nbsp;start_index&nbsp;&quot;:&quot;&nbsp;[&nbsp;end_index&nbsp;]&nbsp;[&nbsp;&quot;:&quot;&nbsp;stride&nbsp;]&nbsp;&quot;)&quot;&nbsp;]`  
`&nbsp;param_name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;identifier`  
`&nbsp;param_value&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;param_value_gen&nbsp;|&nbsp;param_value_typed&nbsp;|&nbsp;param_value_list&nbsp;&nbsp;&nbsp;(&nbsp;to&nbsp;allow&nbsp;for&nbsp;parameter&nbsp;specification,&nbsp;we&nbsp;call&nbsp;out&nbsp;typed&nbsp;parameters&nbsp;)`  
`&nbsp;param_value_gen&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;(&nbsp;alpha&nbsp;|&nbsp;num&nbsp;|&nbsp;&quot;.&quot;&nbsp;|&nbsp;&quot;:&quot;&nbsp;|&nbsp;&quot;+&quot;&nbsp;)&nbsp;*`  
`&nbsp;param_value_typed&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;string&nbsp;|&nbsp;int&nbsp;|&nbsp;float&nbsp;|&nbsp;sci`  
`&nbsp;param_value_list&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;param_value_typed&nbsp;[&nbsp;&quot;,&quot;&nbsp;param_value_typed&nbsp;]&nbsp;*`  
`&nbsp;string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;param_value_gen`  
`&nbsp;int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;[&nbsp;&quot;+&quot;&nbsp;|&nbsp;&quot;-&quot;&nbsp;]&nbsp;digit+`  
`&nbsp;float&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;real&nbsp;numbers,&nbsp;avoiding&nbsp;use&nbsp;of&nbsp;scientific&nbsp;notation`  
`&nbsp;sci&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;real&nbsp;numbers,&nbsp;using&nbsp;scientific&nbsp;notation`  
`&nbsp;identifer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;alpha&nbsp;[&nbsp;alpha&nbsp;|&nbsp;num&nbsp;|&nbsp;&quot;_&quot;&nbsp;]&nbsp;*`  
`&nbsp;start_index&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;int`  
`&nbsp;end_index&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;int`  
`&nbsp;stride&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&nbsp;digit+&nbsp;&nbsp;&nbsp;&nbsp;(python&nbsp;supports&nbsp;negative&nbsp;stride,&nbsp;but&nbsp;no&nbsp;data&nbsp;sources&nbsp;do.)`  
`&nbsp;`

Note existing code uses brackets "\[" "\]" in subset, but this is
discouraged in the URI spec <http://www.ietf.org/rfc/rfc2396.txt>

# Conventions

## Subsetting

<parameter>\[start:stop:stride\] is used to specify dataset subsetting.
Subsetting is handled by the data source. **start** is the first index,
and is zero if not specified. **stop** is the non-inclusive last index,
and is the length if not specified. Negative indices specify index with
respect to the last element. This may not be uniformly supported as it
requires the number of elements is known. **stride** is the index
increment, and is 1 if not specified. See Python conventions for array
indexing.

`&nbsp;5:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;all&nbsp;but&nbsp;the&nbsp;first&nbsp;five&nbsp;elements.`  
`&nbsp;5:20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15&nbsp;elements,&nbsp;the&nbsp;first&nbsp;element&nbsp;is&nbsp;5.`  
`&nbsp;0:100:5&nbsp;&nbsp;elements&nbsp;0,5,10,...,and&nbsp;95.`  
`&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;all&nbsp;elements`  
`&nbsp;::5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;every&nbsp;fifth&nbsp;element`  
`&nbsp;-5:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the&nbsp;last&nbsp;five&nbsp;elements.`

Note some data sources don't follow this convention, such as the OpenDAP
data source. In this case, the existing convention for OpenDAP is used.
Data Sources must clearly document the convention used.

## Physical Parameter Name

An unnamed parameter in the dataSourceParams part should identify the
primary parameter to plot.

`&nbsp;&nbsp;vap:`&lt;file:///data/params.cdf?param1&gt;

When a parameter name is used, the dataset returned ought to be named
using the parameter name. The parameter names should be C-style
identifiers, and when the existing resource contains a name that is not
conforming, then a mapping should be used. For example, an excel
worksheet contains a column "Phase Angle." This column may be identified
as "Phase\_Angle" and the DataSource. The name should be formed by
converting spaces, slashes, and pluses to underscores; prefixing ids
that start with a number with an underscore; and removing other
characters.

`&nbsp;Phase&nbsp;Angle&nbsp;-&gt;&nbsp;Phase_Angle`  
`&nbsp;1&nbsp;-&gt;&nbsp;_1`  
`&nbsp;L-Shell&nbsp;-&gt;&nbsp;LShell`  
`&nbsp;V,&nbsp;km/s&nbsp;-&gt;&nbsp;V_km_s`

When a label contains parentheses, these should be interpreted as
providing a context for the data. In this case, the parenthesis contents
should be mapped as with the label name, when the context cannot be
identified, and then the first parenthesis is replaced with an
underscore.

`&nbsp;Bx(gsm)&nbsp;-&gt;&nbsp;Bx_gsm`  
`&nbsp;Speed(km/s)-&gt;Speed&nbsp;UNITS=km_s`

Note that droplist should use the labels when presenting options, but
then use these rules to create valid names (identifiers).

## reserved Parameter names

Here is a set of parameter names to promote consistency across data
sources. This should not imply that all data sources accept these
parameters. However if such functionality is to be supported, then this
is how the parameter should be specified.

\===timerange=<datumRange>=== Time range subset.
===resolution=<datum>=== Resolution parameter that implies that
averaging is be done to reduce data. ===cadence=<datum>=== Subsetting
parameter that implies that subsampling is be done to reduce data.
===depend0=<name>=== name of the physical parameter to use as the
independent parameter for the primary physical parameter.
===rank2\[=start,stop\]=== create the physical parameter by trimming a
rank 2 table. For example an ascii table or excel worksheet is
inherently rank 2, the first dimension are the records and the second
dimension is the fields. Typically the parameter is extracted by slicing
the second dimension to get a column. Instead, trim the rank 2 table to
create a new rank2 table that is the result.
===skip<RecordType>=<count>=== skip this number of records in the
medium. (e.g. Lines in an ascii file.) ===first<RecordType>=<int>=== use
this record in the medium as the first record. (Row number in an excel
spreadsheet.) ===recCount=<int>=== This parameter is redundant since the
subsetting notation provides the same functionality, but it's often
easier to specify the limit rather than form the end from the start:

`&nbsp;data[25:150]`  
`&nbsp;data[50:175]`

vs

`&nbsp;data[25:]&amp;recCount=125`  
`&nbsp;data[50:]&amp;recCount=125`

### where(condition)

subset with condition. Condition contains gt,lt,=,',and,or,etc to
constrain search. (e.g. constrain in sql query.)

`&nbsp;vap:sql:jbdc:mysql://192.168.0.203:3306/temperatures.sql?table=temperatures&amp;temperature&amp;depend0=time&amp;where(temperature.lt(32.))`

The parameter names in the condition must match the dataset names.

Note this is analogous to the trim operation when the condition is a
MONOTONIC DEPEND dataset.

Consider time.within('2009-01-01') as an alternative to
time.ge('2009-01-01T00:00').and(time.lt('2009-01-02T00:00')). LANL team
has asked for energy ranges (\&energy.within('30to200')). (not
implemented)

### near(time,2009-10-29T15:02)

slice at the index closest to the condition. The first parameter
identifies a dataset and should be a DEPEND of the dataset. The UNIT
property of this dataset is used to parse the second parameter value,
and the index of the closest, relevant value is used.

(not implemented)

### validMin,validMax

### fillValue

### arg\_0,arg\_1,arg\_2,...

arg\_<N> refers to the to Nth positional parameter, and shouldn't be
used for a parameter name.

## URI Encoding

\+ should be used to encode spaces, rather than %20. %2B should be used
to encode +. Spaces occur in these URIs more often, and this improves
readability.

### colloquial URIs

  - these are Strings that can be converted into URIs.
  - spaces in file names are converted into %20.
  - spaces in parameter lists are converted into pluses.
  - pluses in parameter lists are converted into %2B.
  - note that if there are pluses but the URI is valid, then pluses may
    be left alone.

#### Test URIS

  - vap:<file:///home/jbf/Downloads/CRRES_LOID_1991172000000_V1.cdf?3_He++%20Density>
  - vap:<file:///home/jbf/Downloads/CRRES_LOID_1991172000000_V1.cdf?3_He++>
    Density
  - vap:<file:///home/jbf/Downloads/CRRES_LOID_1991172000000_V1.cdf?3_He%2B%2B%20Density>

### Resources

  - <https://sourceforge.net/tracker/?func=detail&aid=3049295&group_id=199733&atid=970682>
  - <https://sourceforge.net/tracker/index.php?func=detail&aid=3004112&group_id=199733&atid=970682>
  - <https://sourceforge.net/tracker/index.php?func=detail&aid=3038349&group_id=199733&atid=970682>
  - <https://sourceforge.net/tracker/index.php?func=detail&aid=3049295&group_id=199733&atid=970682>
  - <https://sourceforge.net/tracker/index.php?func=detail&aid=3056851&group_id=199733&atid=970682>
  - <https://sourceforge.net/tracker/index.php?func=detail&aid=2903189&group_id=199733&atid=970682>
  - <http://trprod.proofstat.com/homepages/webcatalog/cec/specs/special_c.htm>

# Template specs

Currently percents are used to identify template fields, such as
timeFormat=%Y+%j+%H in ascii table parser. When these are
percent-encoded, they are difficult to read. Therefore, the convention
should be to use dollar sign ($) instead of percent, which is valid in a
URI:

`&nbsp;timeFormat=$Y+$J+$H`

Also, a pair of parenthesis following the dollar sign (e.g.
$(H;cadence=6)) should be used to further add template configuration.

`&nbsp;/home/jbf/data/data$Y$J$(H;cadence=6).dat`  
`&nbsp;/home/jbf/data/cluster$(scid;enum=1,2,3,4).dat`

## Automatic GUI creation

It's important to establish norms for URI templates to allow for future
features such as automatic GUI creation. Autoplot 2012b has the first
implementation of automatic GUI creation, based on it's completions.
Another feature that could come out of this is automated testing, where
a script could be exercised through a generated list of known valid
inputs.

## Consider Regular Expressions with named groups

It looks like Java's regular expressions do not support named groups,
but it should be easy to develop. According to
<http://www.petefreitag.com/item/281.cfm>, Python, PHP and .NET support
named groups, so there should be good conventions to follow.

## examples of templates

`$(type=int;validmin=0;validmax=4)`  
`$(version;format='%4.2f')`  
`$(type=string,name=scid;enum=c1,c2,c3,c4,format='%2s',regex='c[1-4]')`

/home/jbf/data/data.bin?encoding=$(enum=pcm,alaw)\&scale=(float;name=scale;when(enum.eq(pcm)))

## reserved names for templates

time fields (see unix date command):
Y,y,m,d,j,H,M,S,ms,us,ps,milliseconds,microseconds,N,nanoseconds,picoseconds

month names: b,B

am/pm: p,P

versioning: v, V, version (note deviation from date format.)

time zone: z, Z

locale-specific time: x, X (note X is skip/ignore elsewhere. Suggest
${date} for locale specific-time, and discourage use of this field.)

ignore / skip: ignore file\_$Y\_$(ignore).dat (note X is used elsewhere:
file\_$Y\_$4X.dat)

### reserved parameter names

cadence

validmin, validmax

enum

type (integer or real)

when: reserved to indicate when optional fields are required.

label: used to apply a label to a data source that doesn't support
labels

units: used to apply a units to a data source that doesn't support units

# Use Cases

## URI Completion

We'd like to allow scheme-aware URI completion. For example, triggering
completion on "vap+" would list the plug-in extensions Autoplot knows
about. Using "<C>" to indicate where the trigger is invoked, here are
other examples:

`&nbsp;vap+`&lt;C&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shows&nbsp;a&nbsp;list&nbsp;of&nbsp;known&nbsp;datasource&nbsp;identifiers&nbsp;(extensions).`  
`&nbsp;vap:jdbc:`&lt;C&gt;`&nbsp;&nbsp;shows&nbsp;a&nbsp;list&nbsp;of&nbsp;known&nbsp;jbdc&nbsp;plugins.`  
`&nbsp;vap:jbdc:mysql://192.168.0.203:3306/`&lt;C&gt;`&nbsp;shows&nbsp;a&nbsp;list&nbsp;of&nbsp;databases.`  
`&nbsp;/`&lt;C&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shows&nbsp;a&nbsp;list&nbsp;of&nbsp;local&nbsp;files&nbsp;in&nbsp;the&nbsp;root&nbsp;directory.`

# Discussion

We wish to uniquely identify datasets with URIs.

The URL is identified to a DataSource, and then the DataSource is used
to produce the dataset. Presently the URL's extension is used to
identify the DataSource type, or when a mime type is available, the mime
type may be used. Example DataSource types include AsciiTableDataSource
(.dat), NetCDFDataSource (.nc), and CdfDataSource (.cdf).

DataSources may advertise additional capabilities, for example the
ability to provide views of a long time series. Clients using this
DataSource may use this interface to get more data from the DataSource.

## URL spec

See <http://gbiv.com/protocols/uri/rfc/rfc3986.html>.

## scheme

In general, the scheme and heir part work as they would any web browser.
They specify a resource that can be accessed and interpreted once the
format is known.

Scheme may be file, http, or ftp. In the future https and sftp may be
supported as well.

LEGACY, WILL BE DROPPED: When a period is found in the scheme, the
prefix before the dash is used to specify the data source type as as
with an extension. For example,

`&nbsp;bin.http://www.autoplot.org/data/autoplot.cdf`

uses the BinaryDataSource (.bin) to load the resource rather than
CdfDataSource (.cdf).

When the URI is qualified with "vap+<ext>:", the data source type is
explicitly specified. For example,

`&nbsp;vap+bin:http://www.autoplot.org/data/autoplot.cdf`

uses the BinaryDataSource (.bin) to load the resource rather than
CdfDataSource (.cdf).

## query section

Here is the spec for the query section, from rfc3986:

`query&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;*(&nbsp;pchar&nbsp;/&nbsp;&quot;/&quot;&nbsp;/&nbsp;&quot;?&quot;&nbsp;)`  
  
`pchar&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;unreserved&nbsp;/&nbsp;pct-encoded&nbsp;/&nbsp;sub-delims&nbsp;/&nbsp;&quot;:&quot;&nbsp;/&nbsp;&quot;@&quot;`  
  
`pct-encoded&nbsp;&nbsp;&nbsp;=&nbsp;&quot;%&quot;&nbsp;HEXDIG&nbsp;HEXDIG`  
  
`unreserved&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;ALPHA&nbsp;/&nbsp;DIGIT&nbsp;/&nbsp;&quot;-&quot;&nbsp;/&nbsp;&quot;.&quot;&nbsp;/&nbsp;&quot;_&quot;&nbsp;/&nbsp;&quot;~&quot;`  
  
`sub-delims&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&quot;!&quot;&nbsp;/&nbsp;&quot;$&quot;&nbsp;/&nbsp;&quot;&amp;&quot;&nbsp;/&nbsp;&quot;'&quot;&nbsp;/&nbsp;&quot;(&quot;&nbsp;/&nbsp;&quot;)&quot;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&quot;*&quot;&nbsp;/&nbsp;&quot;+&quot;&nbsp;/&nbsp;&quot;,&quot;&nbsp;/&nbsp;&quot;;&quot;&nbsp;/&nbsp;&quot;=&quot;`

(and here is the rest, for convenience:)

`fragment&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;*(&nbsp;pchar&nbsp;/&nbsp;&quot;/&quot;&nbsp;/&nbsp;&quot;?&quot;&nbsp;)`  
  
`reserved&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;gen-delims&nbsp;/&nbsp;sub-delims`  
  
`gen-delims&nbsp;&nbsp;=&nbsp;&quot;:&quot;&nbsp;/&nbsp;&quot;/&quot;&nbsp;/&nbsp;&quot;?&quot;&nbsp;/&nbsp;&quot;#&quot;&nbsp;/&nbsp;&quot;[&quot;&nbsp;/&nbsp;&quot;]&quot;&nbsp;/&nbsp;&quot;@&quot;`  
  
`sub-delims&nbsp;&nbsp;=&nbsp;&quot;!&quot;&nbsp;/&nbsp;&quot;$&quot;&nbsp;/&nbsp;&quot;&amp;&quot;&nbsp;/&nbsp;&quot;'&quot;&nbsp;/&nbsp;&quot;(&quot;&nbsp;/&nbsp;&quot;)&quot;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&quot;*&quot;&nbsp;/&nbsp;&quot;+&quot;&nbsp;/&nbsp;&quot;,&quot;&nbsp;/&nbsp;&quot;;&quot;&nbsp;/&nbsp;&quot;=&quot;`  
  
`authority&nbsp;&nbsp;&nbsp;=&nbsp;[&nbsp;userinfo&nbsp;&quot;@&quot;&nbsp;]&nbsp;host&nbsp;[&nbsp;&quot;:&quot;&nbsp;port&nbsp;]`  
  
`URI&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;scheme&nbsp;&quot;:&quot;&nbsp;hier-part&nbsp;[&nbsp;&quot;?&quot;&nbsp;query&nbsp;]&nbsp;[&nbsp;&quot;#&quot;&nbsp;fragment&nbsp;]`  
  
`hier-part&nbsp;&nbsp;&nbsp;=&nbsp;&quot;//&quot;&nbsp;authority&nbsp;path-abempty`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;path-absolute`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;path-rootless`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;path-empty`  
  
`scheme&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;ALPHA&nbsp;*(&nbsp;ALPHA&nbsp;/&nbsp;DIGIT&nbsp;/&nbsp;&quot;+&quot;&nbsp;/&nbsp;&quot;-&quot;&nbsp;/&nbsp;&quot;.&quot;&nbsp;)`  
  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;foo://example.com:8042/over/there?name=ferret#nose`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\_/&nbsp;&nbsp;&nbsp;\______________/\_________/&nbsp;\_________/&nbsp;\__/`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scheme&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;authority&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;path&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;query&nbsp;&nbsp;&nbsp;fragment`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;_____________________|__`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;\&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`&lt;urn:example:animal:ferret:nose&gt;

There should be a one-to-one mapping to an xml tree that configures the
DataSource. This way, an xml schema can be used to construct and verify
valid URLs.

ftp://nssdcftp.gsfc.nasa.gov/spacecraft\_data/omni/omni2\_1972.dat?time=field0\&timeFormat=$Y+$d+$H\&column=field17

``` xml
<datasource type=".dat" >
  <file>ftp://nssdcftp.gsfc.nasa.gov/spacecraft_data/omni/omni2_1972.dat</file>
  <time>field0</time>
  <timeFormat>$Y $d $H</timeFormat>
  <column>field17</column>
</datasource>
```

And then .dat is resolved to AsciiTableDataSource elsewhere.

## fragment

Often people want to grab resources from a server which takes
parameters, and in this case a hash \# could be used to indicate the
parameters are for the server, not the client data source, and the
fragment contains the parameters.

This has not been decided, and it has also been proposed that hash be
used to delimit filters to be applied after data is loaded.

