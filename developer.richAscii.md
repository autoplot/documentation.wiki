In the 2011 version of Autoplot, the ascii file parser can now parse the
file's "rich headers" which provide more metadata than the Ascii parser
did before. Note the parser should parse existing documents just the
same as before, but these rich headers allow ascii files to be created
and used that allow more precise representation of the data. For
example, ascii files could have a label and units specified for each
column, like so:

`#&nbsp;time&nbsp;density(/cc)`  
`2011-01-01T00:00&nbsp;0.12`  
`2011-01-01T00:01&nbsp;0.14`

When data providers have the freedom to pick a data format, they may
choose to use rich ASCII headers. These use JSON-formatted structures to
identify metadata for each column, such as labels and units, but also
fill data, suggested axis ranges, log/lin axis settings. Also
dependencies between columns can be declared.

`#&nbsp;{&nbsp;&quot;time&quot;:&nbsp;{&nbsp;LABEL:&nbsp;&quot;Time_UTC&quot;,&nbsp;UNITS:&quot;UTC&quot;&nbsp;},`  
`#&nbsp;&nbsp;&nbsp;&quot;density&quot;:&nbsp;{&nbsp;LABEL:&nbsp;&quot;Density&quot;,&nbsp;SCALE_MIN:0.01,&nbsp;SCALE_MAX:100,&nbsp;SCALE_TYPE:LOG,&nbsp;UNITS:&quot;/cc&quot;&nbsp;}&nbsp;}`  
`#&nbsp;time&nbsp;density`  
`2011-01-01T00:00&nbsp;0.12`  
`2011-01-01T00:01&nbsp;0.14`

# format

`#&nbsp;{`  
`#&nbsp;&nbsp;&nbsp;&nbsp;`&lt;NAME_I&gt;`:&nbsp;{&nbsp;`&lt;PROP_J&gt;`:`&lt;VALUE_J&gt;`,&nbsp;...&nbsp;}`  
`#&nbsp;}`  
`#&nbsp;`&lt;NAME_0&gt;`&nbsp;`&lt;NAME_1&gt;`&nbsp;`&lt;NAME_2&gt;  
&lt;DATA_0&gt;`&nbsp;`&lt;DATA_1&gt;`&nbsp;`&lt;DATA_2&gt;  
`...`

NAME\_I should be a Java or C style identifier. (Exceptions like "L\*"
work, but will be assigned a slightly different name for the QDataSet,
which must have a conforming name.)

Where PROP\_J is from QDataSet and can be:

`VALID_MIN,&nbsp;number,&nbsp;inclusive&nbsp;of&nbsp;the&nbsp;valid&nbsp;values.&nbsp;&nbsp;VALID_MIN=0&nbsp;means&nbsp;0&nbsp;is&nbsp;valid&nbsp;but&nbsp;-1&nbsp;is&nbsp;not.`  
`VALID_MAX,&nbsp;number,&nbsp;inclusive&nbsp;of&nbsp;the&nbsp;valid&nbsp;value.&nbsp;&nbsp;&nbsp;VALID_MAX=1000&nbsp;means&nbsp;1000&nbsp;is&nbsp;valid&nbsp;(TODO:&nbsp;verify&nbsp;this.)`  
`FILL_VALUE,&nbsp;number,&nbsp;value&nbsp;to&nbsp;consider&nbsp;invalid.&nbsp;&nbsp;&nbsp;FILL_VALUE=0&nbsp;means&nbsp;0&nbsp;is&nbsp;invalid.`  
`SCALE_MIN,&nbsp;number,&nbsp;suggest&nbsp;scale&nbsp;range`  
`SCALE_MAX,&nbsp;number,&nbsp;suggest&nbsp;scale&nbsp;range`  
`SCALE_TYPE,&nbsp;string,&nbsp;suggest&nbsp;scale&nbsp;type:&nbsp;'linear'&nbsp;or&nbsp;'log'`  
`LABEL,&nbsp;string,&nbsp;short&nbsp;label&nbsp;for&nbsp;the&nbsp;column,&nbsp;used&nbsp;for&nbsp;the&nbsp;Y&nbsp;axis&nbsp;of&nbsp;plots.&nbsp;&nbsp;The&nbsp;NAME&nbsp;is&nbsp;used&nbsp;by&nbsp;default.`  
`TITLE,&nbsp;string,&nbsp;title&nbsp;of&nbsp;the&nbsp;column,&nbsp;used&nbsp;above&nbsp;plots&nbsp;for&nbsp;example.&nbsp;&nbsp;LABEL&nbsp;is&nbsp;used&nbsp;by&nbsp;default.`  
`RENDER_TYPE,&nbsp;string,&nbsp;&quot;scatter&quot;&nbsp;&quot;nnSpectrogram&quot;&nbsp;&quot;series&quot;&nbsp;&quot;spectrogram&quot;`  
`UNITS,&nbsp;string,&nbsp;units&nbsp;string&nbsp;that&nbsp;is&nbsp;made&nbsp;into&nbsp;canonical&nbsp;das2&nbsp;units.&nbsp;&nbsp;A&nbsp;list&nbsp;of&nbsp;defined&nbsp;units&nbsp;will&nbsp;be&nbsp;made&nbsp;available.&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;Note&nbsp;units&nbsp;like&nbsp;&quot;seconds&nbsp;since&nbsp;2010-01-01T00:00&quot;&nbsp;can&nbsp;be&nbsp;used&nbsp;for&nbsp;times.&nbsp;&nbsp;These&nbsp;are&nbsp;non-leap-seconds&nbsp;since&nbsp;the&nbsp;UT&nbsp;time.`  
`&nbsp;&nbsp;&nbsp;&quot;UTC&quot;&nbsp;should&nbsp;be&nbsp;used&nbsp;to&nbsp;indicate&nbsp;that&nbsp;the&nbsp;time&nbsp;is&nbsp;an&nbsp;ISO8601&nbsp;formatted&nbsp;time&nbsp;(2016-06-16T01:23).`

Structural properties allow for more complex data:

`DIMENSION,&nbsp;array&nbsp;of&nbsp;ints`  
`&nbsp;&nbsp;&quot;[]&quot;&nbsp;(default&nbsp;is&nbsp;a&nbsp;scalar)`  
`&nbsp;&nbsp;&quot;[1]&quot;&nbsp;is&nbsp;also&nbsp;interpreted&nbsp;as&nbsp;a&nbsp;scalar.`  
`&nbsp;&nbsp;&quot;[3]&quot;&nbsp;(three&nbsp;element&nbsp;vector)&nbsp;`  
`&nbsp;&nbsp;&quot;[20,30]&quot;&nbsp;(qube&nbsp;of&nbsp;60&nbsp;elements).`  
`ELEMENT_NAMES,&nbsp;array&nbsp;of&nbsp;strings,&nbsp;C-style&nbsp;(encouraged)&nbsp;identifier&nbsp;for&nbsp;each&nbsp;element.&nbsp;&nbsp;`  
`ELEMENT_LABELS,&nbsp;array&nbsp;of&nbsp;strings,&nbsp;Human-readable&nbsp;label&nbsp;for&nbsp;each&nbsp;column&nbsp;of&nbsp;the&nbsp;parameter.`  
`DEPEND_1,&nbsp;string,&nbsp;refers&nbsp;to&nbsp;another&nbsp;column's&nbsp;NAME&nbsp;to&nbsp;assign&nbsp;values&nbsp;for&nbsp;the&nbsp;rank&nbsp;2&nbsp;qube&nbsp;of&nbsp;data.`  
`DEPEND_0,&nbsp;string,&nbsp;refers&nbsp;to&nbsp;another&nbsp;column's&nbsp;NAME&nbsp;to&nbsp;assign&nbsp;values&nbsp;for&nbsp;the&nbsp;of&nbsp;data.&nbsp;&nbsp;By&nbsp;default,&nbsp;the&nbsp;first&nbsp;column&nbsp;is&nbsp;used,&nbsp;but&nbsp;this&nbsp;can&nbsp;override.`  
`ENUM,&nbsp;array&nbsp;of&nbsp;string,&nbsp;enumerated&nbsp;data&nbsp;type.&nbsp;&nbsp;0=the&nbsp;first&nbsp;element,&nbsp;1=second&nbsp;element,&nbsp;etc.`

Any root-level JSON object that describes data will contain either:

`START_COLUMN,&nbsp;integer,&nbsp;starting&nbsp;column&nbsp;for&nbsp;the&nbsp;data,&nbsp;where&nbsp;0&nbsp;is&nbsp;the&nbsp;first&nbsp;column,&nbsp;or`  
`VALUES,&nbsp;array&nbsp;of&nbsp;doubles,&nbsp;values&nbsp;are&nbsp;defined&nbsp;in&nbsp;the&nbsp;rich&nbsp;header&nbsp;and&nbsp;not&nbsp;in&nbsp;the&nbsp;table&nbsp;below.&nbsp;&nbsp;This&nbsp;is&nbsp;typically&nbsp;used&nbsp;for&nbsp;DEPEND_1.`

All other root-level JSON objects are considered to be metadata. Note
too that each JSON object can contain arbitrary tags to be interpreted
as metadata.

## \_JSON\_ATTRIBUTES

The root-level JSON object called "\_GLOBAL\_METADATA" identifies
properties of the ascii file that follows. This may include the nodes:

`&nbsp;&nbsp;DELIMITER&nbsp;&nbsp;&mdash;&nbsp;COMMA&nbsp;or&nbsp;WHITESPACE`  
`&nbsp;&nbsp;FORMAT&nbsp;&mdash;&nbsp;fortran&nbsp;style&nbsp;specifier`  
`&nbsp;&nbsp;METADATA_STANDARD&nbsp;&mdash;&nbsp;ISTP&nbsp;or&nbsp;QDataSet.&nbsp;&nbsp;Default&nbsp;is&nbsp;Autoplot&rsquo;s&nbsp;QDataSet`  
`&nbsp;&nbsp;ENDIAN&nbsp;-&nbsp;BIG&nbsp;or&nbsp;LITTLE&nbsp;if&nbsp;binary,&nbsp;ignored&nbsp;if&nbsp;text.`

Note ENDIAN is present only because we want to reserve the option to
allow the file following the JSON header to be binary data, used in
conjunction with the FORMAT specifier. This binary data would begin
following the last newline character (13 or 10) following the last hash
(\#) symbol.

## Enumerations

The LANL CRRES dataset has a number of enumerations in it, and it would
be nice if we could improve support for this:

  - Make sure this can easily be plotted, and the events bar comes up by
    default.
  - Need to define way to specify colors. e.g. ENUM\_COLORS=\[ "red",
    "yellow", "green", "\#FFEE00" \]

Purpose: Develop a spec for rich headers for ascii data files. This
continues a discussion started around Nov 17, 2010 about specifying a
richer format for ascii headers. This discussion involved Jeremy,
Reiner, Jonathon, and Mike from LANL.

# Resolutions So Far

  - JSON to be used as a format for the headers. Comment character is
    added to each line.
  - QDataSet tags should be used when appropriate.
    (TITLE,UNITS,LABEL,etc)

# Examples

SCALE\_MIN/SCALE\_MAX would be used often (precise):

`#&nbsp;{&nbsp;&quot;TIME&quot;:&nbsp;{&nbsp;&quot;LABEL&quot;:&nbsp;&quot;Time_UTC&quot;,&nbsp;START_COLUMN=0,&nbsp;UNITS=&quot;UTC&quot;&nbsp;},`  
`#&nbsp;&nbsp;&nbsp;&quot;DENSITY&quot;:&nbsp;{&nbsp;&quot;LABEL&quot;:&nbsp;&quot;Density&quot;,&nbsp;&quot;SCALE_MIN&quot;:0.01,&nbsp;&quot;SCALE_MAX&quot;:100,&nbsp;&quot;SCALE_TYPE&quot;:&quot;LOG&quot;,&nbsp;START_COLUMN=1,&nbsp;UNITS:&quot;cc**-3&quot;&nbsp;}&nbsp;}`  
`#&nbsp;TIME&nbsp;DENSITY&nbsp;`  
`2011-01-01T00:00&nbsp;0.12`  
`2011-01-01T00:01&nbsp;0.14`

Dimension property embeds higher rank data:

`#&nbsp;{&nbsp;&quot;Time&quot;:&nbsp;{&nbsp;&quot;UNITS&quot;:&quot;UTC&quot;&nbsp;}`  
`#&nbsp;&nbsp;&nbsp;&quot;B_gsm&quot;:&nbsp;{&nbsp;&quot;UNITS&quot;:&quot;nT&quot;,&nbsp;DIMENSION=[3]&nbsp;}&nbsp;}`  
`2011-01-01T00:00&nbsp;0.12&nbsp;0.13&nbsp;0.14`  
`2011-01-01T00:01&nbsp;0.14&nbsp;0.15&nbsp;0.16`

Dimension property embeds higher rank data, ELEMENTS allows components
to be accessed

`#&nbsp;{&nbsp;&quot;Time&quot;:&nbsp;{&nbsp;&quot;UNITS&quot;:&quot;UTC&quot;&nbsp;}`  
`#&nbsp;&nbsp;&nbsp;&quot;B_gsm&quot;:&nbsp;{&nbsp;&quot;UNITS&quot;:&quot;nT&quot;,&nbsp;DIMENSION=[3],&nbsp;ELEMENTS={&nbsp;&quot;Bx&quot;,&nbsp;&quot;By&quot;,&nbsp;&quot;Bz&quot;&nbsp;}&nbsp;}`  
`2011-01-01T00:00&nbsp;0.12&nbsp;0.13&nbsp;0.14`  
`2011-01-01T00:01&nbsp;0.14&nbsp;0.15&nbsp;0.16`

# Use Cases

  - encode data that is impossible to derive using parser: e.g.
    VALID\_MIN
  - enrich existing products to make them more useful
  - decorate other people's existing products.

# Connecting JSON Record to Table Column

{ <name>: { props } } where name is the legacy name for the column.

Two tags connect describe rank 2 data:

DIMENSION=\[5\] indicates this will take 5 columns. By default they are
named NAME\_x, where x=0,1,2,... and NAME is the name of the dataset or
by the column names when they start with the same letters. E.g. BGSM\_X
starts with BGSM. DIMENSION=\[10,10\] means 100 elements are specified
for the rank 3 dataset. A 1-D array may be specified as a scalar
(DIMENSION=5).

ELEMENTS=\[ 'e0', 'e1', 'e2' \]. These identify the column names, and
the columns must be adjacent.

`#&nbsp;E_SPEC&nbsp;{`  
`#&nbsp;&nbsp;&nbsp;DIMENSION=&nbsp;5,`  
`#&nbsp;&nbsp;&nbsp;ELEMENTS=[&nbsp;'e1',&nbsp;'e2',&nbsp;'e3',&nbsp;'e4',&nbsp;'e5'&nbsp;]`  
`#}`  
`TIME&nbsp;e1&nbsp;e2&nbsp;e3&nbsp;e4&nbsp;e5`  
`&nbsp;`

Jon/Reiner: We talked about having "global" properties, such as the
rec\_count and record format.

`#&nbsp;{&nbsp;&quot;&quot;:&nbsp;{&nbsp;REC_COUNT:1440,&nbsp;FORMAT=&quot;ISO8601,f5.2&quot;&nbsp;},&nbsp;`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&quot;TIME&quot;:&nbsp;{&nbsp;LABEL:&nbsp;&quot;Time_UTC&quot;,&nbsp;&quot;COLUMNS&quot;:&nbsp;0},`  
`#&nbsp;&nbsp;&nbsp;&quot;DENSITY&quot;:&nbsp;{&nbsp;LABEL:&nbsp;&quot;Density&quot;,&nbsp;SCALE_MIN:0.01,&nbsp;SCALE_MAX:100,&nbsp;SCALE_TYPE:LOG,&nbsp;&quot;COLUMNS&quot;:1&nbsp;}&nbsp;}`  
`#&nbsp;TIME&nbsp;DENSITY&nbsp;`  
`2011-01-01T00:00&nbsp;0.12&nbsp;`  
`2011-01-01T00:01&nbsp;0.14`  
  
  
`#&nbsp;B_gsm:&nbsp;{&nbsp;UNITS:nT,&nbsp;DIMENSION=3,&nbsp;ELEMENTS={&nbsp;Bx,&nbsp;By,&nbsp;Bz&nbsp;},&nbsp;&quot;START_COLUMN&quot;:1}`

# Examples

  - <http://jfaden.net:8080/hudson/job/autoplot-test030/lastSuccessfulBuild/artifact/19820105_1981-025_CPA_l2_fcf-001.txt>
  - <http://jfaden.net:8080/hudson/job/autoplot-test030/lastSuccessfulBuild/artifact/CRRES_mod_20121213.txt>
  - <http://jfaden.net:8080/hudson/job/autoplot-test030/lastSuccessfulBuild/artifact/proton_density.dat>

# 20160610

  - This has evolved quite a bit, and is in production at LANL.
  - We started a github site to contain examples, so we can lock it
    down.
  - <https://github.com/JSONheadedASCII/examples>

Jeremy's thoughts for the day:

  - Earlier specs (above) were way too permissive. Only strict JSON
    should be used, and only one JSON block.

# 20160621

Jeremy Faden, Steve Morley, and Brian Larson met to sync up the
specification for Rich ASCII. LANL calls this "JSON Headed ASCII" and it
loosely refers to the same spec as Rich ASCII. They use this format
extensively in their processing at LANL.

  - There should be a JSON\_SPEC block that contains metadata for
    parsing. This would include fields like DELIMITER, FORMAT,
    METADATA\_STANDARD (ISTP is supported, for example), and ENDIAN for
    when binary format specifiers are used.
      - DELIMITER - COMMA or WHITESPACE (default)
      - FORMAT - Fortran style specifier
      - METADATA\_STANDARD - ISTP or QDataSet (default)
      - ENDIAN - BIG or LITTLE (default)
  - Any block which contains VALUES or START\_COLUMN describes data.
  - Any block not containing these is metadata, and systems are
    encouraged to convey this for human interpretation.
  - "Rank 3" data will be supported, where DIMENSION={5,6} would mean
    that the 30 numbers are actually a stream of 2-D arrays.
  - When the METADATA\_STANDARD is not specified, QDataSet tags (NAME,
    TITLE, LABEL, TYPICAL\_MIN, TYPICAL\_MAX, VALID\_MIN, VALID\_MAX,
    FILL\_VALUE, etc) are used. Should METADATA\_STANDARD='ISTP' then
    their tags are used (FILLVAL, LABLAXIS, VAR\_NOTES, etc).
  - Encoding for the JSON portion will always be UTF-8.
  - Binary formats should be hidden for now, where this is a possible
    extension. The binary form would start following the newline and
    carriage return characters (10 and 13) after the closing JSON brace.
  - Autoplot may allow the JSON spec to be external to the data, so that
    one JSON spec could describe multiple files, and also so that a JSON
    spec might be added to an existing product, but this extension is
    not a required feature to be implemented by libraries.

# See Also

  - <https://github.com/JSONheadedASCII>

