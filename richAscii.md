Autoplot can parse "Rich ASCII," which are data files containing data
and metadata in a prescribed format developed jointly with Los Alamos
National Labs, in their SpacePy software. (Note it is also called
JSON-Headed ASCII.) These rich headers allow ascii files to be created
and used that allow more precise representation of the data. For
example, ASCII files could have a label and units specified for each
column, like so:

`#&nbsp;{`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&quot;Epoch&quot;:&nbsp;{`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;START_COLUMN&quot;:&nbsp;0,`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;UNITS&quot;:&nbsp;&quot;UTC&quot;`  
`#&nbsp;&nbsp;&nbsp;&nbsp;},`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&quot;density&quot;:&nbsp;{`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;FILL_VALUE&quot;:&nbsp;-1.0E31,`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;LABEL&quot;:&nbsp;&quot;density&nbsp;(cm**-3)&quot;,`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;START_COLUMN&quot;:&nbsp;1,`  
`#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;UNITS&quot;:&nbsp;&quot;cm**-3&quot;,`  
`#&nbsp;&nbsp;&nbsp;&nbsp;}`  
`#&nbsp;}`  
`2015-03-21T00:00:00.476Z&nbsp;2.0834`  
`2015-03-21T00:00:06.976Z&nbsp;2.0829`

The following properties can be attached to each variable:

`VALID_MIN,&nbsp;number,&nbsp;inclusive&nbsp;of&nbsp;the&nbsp;valid&nbsp;values.&nbsp;&nbsp;VALID_MIN=0&nbsp;means&nbsp;0&nbsp;is&nbsp;valid&nbsp;but&nbsp;-1&nbsp;is&nbsp;not.`  
`VALID_MAX,&nbsp;number,&nbsp;inclusive&nbsp;of&nbsp;the&nbsp;valid&nbsp;value.&nbsp;&nbsp;&nbsp;VALID_MAX=1000&nbsp;means&nbsp;1000&nbsp;is&nbsp;valid,&nbsp;but&nbsp;1000.00001&nbsp;is&nbsp;not.`  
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

# Examples

SCALE\_MIN/SCALE\_MAX:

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

# Examples

  - <http://jfaden.net/jenkins/job/autoplot-test030/lastSuccessfulBuild/artifact/19820105_1981-025_CPA_l2_fcf-001.txt>
  - <http://jfaden.net/jenkins/job/autoplot-test030/lastSuccessfulBuild/artifact/CRRES_mod_20121213.txt>
  - <http://jfaden.net/jenkins/job/autoplot-test030/lastSuccessfulBuild/artifact/proton_density.dat>

# See Also

  - <https://github.com/JSONheadedASCII>

