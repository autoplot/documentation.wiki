1.  QFunction

<!-- end list -->

1.  1.  From autoplot.org

Jump to: \[navigation\](\#column-one), \[search\](\#searchInput)

Definitive Page On QFunctions

A QFunction is a representation for a data function that tries to reuse
as much of the QDataSet interface as possible. A QFunction takes N
parameters as input and returns M parameters as output. The QFunction
interface is simply a value() method that takes a rank 1 dataset as
input and returns a rank 1 dataset as output. Also a method
exampleInput() returns an example of an input used for the function.
This allows for discovery of the function, identifying units, valid
ranges, and cadences for inputs.

\`\`\`

`interface&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;&nbsp;//&nbsp;rank&nbsp;1&nbsp;input&nbsp;of&nbsp;N&nbsp;parameters&nbsp;and&nbsp;rank&nbsp;1&nbsp;output&nbsp;of&nbsp;M&nbsp;values.`  
`&nbsp;&nbsp;QDataSet&nbsp;exampleInput();`  
`}`

\`\`\`

\`\`\`

`class&nbsp;DemoFunction&nbsp;implements&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;public&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;Ops.sin(&nbsp;in&nbsp;);`  
`&nbsp;&nbsp;}`  
`&nbsp;&nbsp;public&nbsp;QDataSet&nbsp;exampleInput()&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MutablePropertyDataSet&nbsp;bds=&nbsp;new&nbsp;DDataSet(2,1);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.UNITS,&nbsp;Units.dimensionless&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.TYPICAL_MIN,&nbsp;-Math.PI&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.TYPICAL_MAX,&nbsp;Math.PI&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DDataSet&nbsp;v=&nbsp;DDataSet.wrap(&nbsp;0.&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v.putProperty(&nbsp;QDataSet.BUNDLE_0,&nbsp;bds&nbsp;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;v;`  
`}`

\`\`\`

This is slightly extended to simply implementations and allow for more
efficient use when multiple invocations will be made:

\`\`\`

`interface&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;&nbsp;//`  
`&nbsp;&nbsp;QDataSet&nbsp;values(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;//&nbsp;rank&nbsp;2&nbsp;input&nbsp;and&nbsp;rank&nbsp;2&nbsp;output.`  
`&nbsp;&nbsp;QDataSet&nbsp;exampleInput();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;`  
`&nbsp;&nbsp;QDataSet&nbsp;exampleOutput();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;call&nbsp;this&nbsp;when&nbsp;you&nbsp;just&nbsp;need&nbsp;the&nbsp;output.`  
`}`

\`\`\`

Note that implementations of a QFunction may simply check the the
BUNDLE\\\_0 pointer has not changed to know that none of the properties
have changed.

Here is how QDataSet properties are interpreted in this case:

\`\`\`

`&nbsp;&nbsp;&nbsp;*&nbsp;discover&nbsp;an&nbsp;example&nbsp;input.&nbsp;&nbsp;Result&nbsp;is&nbsp;a&nbsp;rank&nbsp;1&nbsp;bundle&nbsp;QDataSet.`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;QFunction&nbsp;ff=&nbsp;TestFunction();`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;ff.exampleInput().length();&nbsp;&nbsp;//&nbsp;how&nbsp;many&nbsp;parameters&nbsp;the&nbsp;function&nbsp;takes`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;QDataSet&nbsp;bds=&nbsp;ff.exampleInput().property(&nbsp;QDataSet.BUNDLE_0&nbsp;);&nbsp;&nbsp;//&nbsp;get&nbsp;the&nbsp;bundle&nbsp;descriptor`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;;&nbsp;to&nbsp;discover&nbsp;properties&nbsp;of&nbsp;the&nbsp;first&nbsp;(0th)&nbsp;parameter:`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.UNITS&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;function&nbsp;should&nbsp;handle&nbsp;convertible&nbsp;units&nbsp;(e.g.&nbsp;TimeAxes&nbsp;Ephemeris).`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.VALID_MIN&nbsp;)&nbsp;&nbsp;&nbsp;//&nbsp;absolute&nbsp;limits&nbsp;of&nbsp;domain&nbsp;of&nbsp;the&nbsp;function`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.VALID_MAX&nbsp;)`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.TYPICAL_MIN&nbsp;)&nbsp;//&nbsp;domain&nbsp;of&nbsp;the&nbsp;function&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.TYPICAL_MAX&nbsp;)`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.CADENCE&nbsp;)&nbsp;//&nbsp;granularity&nbsp;of&nbsp;the&nbsp;function&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.LABEL&nbsp;)&nbsp;&nbsp;&nbsp;//&nbsp;label&nbsp;for&nbsp;the&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;*&nbsp;slice(0)&nbsp;is&nbsp;the&nbsp;first&nbsp;argument,&nbsp;slice(1)&nbsp;would&nbsp;be&nbsp;the&nbsp;second,&nbsp;etc.`  
`&nbsp;&nbsp;&nbsp;*&nbsp;This&nbsp;would&nbsp;be&nbsp;a&nbsp;bundle.`

\`\`\`

1.  Rank handling

QFunctions have two methods: value() and values(). \`value\` always
takes a rank 1 bundle. Even if this is just one parameter, then this
must be a bundle of the one parameter. \`values\` is always a rank 2.
The class AbstractQFunction is intended to simply writing QFunctions by
implementing a values method that calls the value method for each input
of the rank 2 array. This allows the QFunctions to be implemented more
efficiently when a lookup must be done before a result can be formed.
For example, at the Plasma Wave group, we implement functions by posting
the input to a server and then returning the result.

Retrieved from

`&nbsp;&nbsp;&nbsp;&quot;&lt;`&lt;http://autoplot.org//QFunction&gt;`&gt;&quot;`

1.  1.  Views

`&nbsp;-&nbsp;[Article](/QFunction&nbsp;&quot;View&nbsp;the&nbsp;content&nbsp;page&nbsp;[c]&quot;)`

`&nbsp;-&nbsp;[Discussion](/wiki/index.php?title=Talk:QFunction&amp;action=edit&nbsp;&quot;Discussion&nbsp;about&nbsp;the&nbsp;content&nbsp;page&nbsp;[t]&quot;)`

`&nbsp;-&nbsp;[View`  
`&nbsp;&nbsp;&nbsp;source](/wiki/index.php?title=QFunction&amp;action=edit&nbsp;&quot;This&nbsp;page&nbsp;is&nbsp;protected.&nbsp;You&nbsp;can&nbsp;view&nbsp;its&nbsp;source.&nbsp;[e]&quot;)`

`&nbsp;-&nbsp;[History](/wiki/index.php?title=QFunction&amp;action=history&nbsp;&quot;Past&nbsp;versions&nbsp;of&nbsp;this&nbsp;page.&nbsp;[h]&quot;)`

1.  1.  Personal tools

`&nbsp;-&nbsp;[Log&nbsp;in&nbsp;/&nbsp;create`  
`&nbsp;&nbsp;&nbsp;account](/wiki/index.php?title=Special:Userlogin&amp;returnto=QFunction&nbsp;&quot;You&nbsp;are&nbsp;encouraged&nbsp;to&nbsp;log&nbsp;in,&nbsp;it&nbsp;is&nbsp;not&nbsp;mandatory&nbsp;however.&nbsp;[o]&quot;)`

\[\](/Main\_Page "Visit the Main Page \[z\]")

1.  1.  Navigation

`&nbsp;-&nbsp;[Main&nbsp;Page](/Main_Page&nbsp;&quot;Visit&nbsp;the&nbsp;Main&nbsp;Page&nbsp;[z]&quot;)`

`&nbsp;-&nbsp;[Community`  
`&nbsp;&nbsp;&nbsp;portal](/autoplot.org:Community_Portal&nbsp;&quot;About&nbsp;the&nbsp;project,&nbsp;what&nbsp;you&nbsp;can&nbsp;do,&nbsp;where&nbsp;to&nbsp;find&nbsp;things&quot;)`

`&nbsp;-&nbsp;[Current`  
`&nbsp;&nbsp;&nbsp;events](/Current_events&nbsp;&quot;Find&nbsp;background&nbsp;information&nbsp;on&nbsp;current&nbsp;events&quot;)`

`&nbsp;-&nbsp;[Recent`  
`&nbsp;&nbsp;&nbsp;changes](/Special:Recentchanges&nbsp;&quot;The&nbsp;list&nbsp;of&nbsp;recent&nbsp;changes&nbsp;in&nbsp;the&nbsp;wiki.&nbsp;[r]&quot;)`

`&nbsp;-&nbsp;[Random&nbsp;page](/Special:Random&nbsp;&quot;Load&nbsp;a&nbsp;random&nbsp;page&nbsp;[x]&quot;)`

`&nbsp;-&nbsp;[Help](/Help:Contents&nbsp;&quot;The&nbsp;place&nbsp;to&nbsp;find&nbsp;out.&quot;)`

`&nbsp;-&nbsp;[Donations](/autoplot.org:Site_support&nbsp;&quot;Support&nbsp;us&quot;)`

1.  1.  Search

&nbsp;

1.  1.  Toolbox

`&nbsp;-&nbsp;[What&nbsp;links`  
`&nbsp;&nbsp;&nbsp;here](/Special:Whatlinkshere/QFunction&nbsp;&quot;List&nbsp;of&nbsp;all&nbsp;wiki&nbsp;pages&nbsp;that&nbsp;link&nbsp;here&nbsp;[j]&quot;)`

`&nbsp;-&nbsp;[Related`  
`&nbsp;&nbsp;&nbsp;changes](/Special:Recentchangeslinked/QFunction&nbsp;&quot;Recent&nbsp;changes&nbsp;in&nbsp;pages&nbsp;linked&nbsp;from&nbsp;this&nbsp;page&nbsp;[k]&quot;)`

`&nbsp;-&nbsp;[Upload&nbsp;file](/Special:Upload&nbsp;&quot;Upload&nbsp;images&nbsp;or&nbsp;media&nbsp;files&nbsp;[u]&quot;)`

`&nbsp;-&nbsp;[Special`  
`&nbsp;&nbsp;&nbsp;pages](/Special:Specialpages&nbsp;&quot;List&nbsp;of&nbsp;all&nbsp;special&nbsp;pages&nbsp;[q]&quot;)`

`&nbsp;-&nbsp;[Printable`  
`&nbsp;&nbsp;&nbsp;version](/wiki/index.php?title=QFunction&amp;printable=yes&nbsp;&quot;Printable&nbsp;version&nbsp;of&nbsp;this&nbsp;page&nbsp;[p]&quot;)`

`&nbsp;-&nbsp;[Permanent`  
`&nbsp;&nbsp;&nbsp;link](/wiki/index.php?title=QFunction&amp;oldid=2682&nbsp;&quot;Permanent&nbsp;link&nbsp;to&nbsp;this&nbsp;version&nbsp;of&nbsp;the&nbsp;page&quot;)`

\[\!\[Powered by
MediaWiki\](/wiki/skins/common/images/poweredby\_mediawiki\_88x31.png)\](http://www.mediawiki.org/)

`&nbsp;-&nbsp;This&nbsp;page&nbsp;was&nbsp;last&nbsp;modified&nbsp;18:43,&nbsp;14&nbsp;March&nbsp;2011.`

`&nbsp;-&nbsp;This&nbsp;page&nbsp;has&nbsp;been&nbsp;accessed&nbsp;1,503&nbsp;times.`

`&nbsp;-&nbsp;[Privacy`  
`&nbsp;&nbsp;&nbsp;policy](/autoplot.org:Privacy_policy&nbsp;&quot;autoplot.org:Privacy&nbsp;policy&quot;)`

`&nbsp;-&nbsp;[About`  
`&nbsp;&nbsp;&nbsp;autoplot.org](/autoplot.org:About&nbsp;&quot;autoplot.org:About&quot;)`

`&nbsp;-&nbsp;[Disclaimers](/autoplot.org:General_disclaimer&nbsp;&quot;autoplot.org:General&nbsp;disclaimer&quot;)`

