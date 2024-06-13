# Definitive Guide to QFunctions

A QFunction is a representation for a data function that tries to reuse
as much of the QDataSet interface as possible. A QFunction takes N
parameters as input and returns M parameters as output. The QFunction
interface is simply a value() method that takes a rank 1 dataset as
input and returns a rank 1 dataset as output. Also a method
exampleInput() returns an example of an input used for the function.
This allows for discovery of the function, identifying units, valid
ranges, and cadences for inputs.

`&nbsp;interface&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;&nbsp;//&nbsp;rank&nbsp;1&nbsp;input&nbsp;of&nbsp;N&nbsp;parameters&nbsp;and&nbsp;rank&nbsp;1&nbsp;output&nbsp;of&nbsp;M&nbsp;values.`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;exampleInput();`  
`&nbsp;}`

`&nbsp;class&nbsp;DemoFunction&nbsp;implements&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;&nbsp;public&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;Ops.sin(&nbsp;in&nbsp;);`  
`&nbsp;&nbsp;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;public&nbsp;QDataSet&nbsp;exampleInput()&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MutablePropertyDataSet&nbsp;bds=&nbsp;new&nbsp;DDataSet(2,1);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.UNITS,&nbsp;Units.dimensionless&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.TYPICAL_MIN,&nbsp;-Math.PI&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds.putProperty(&nbsp;0,&nbsp;QDataSet.TYPICAL_MAX,&nbsp;Math.PI&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DDataSet&nbsp;v=&nbsp;DDataSet.wrap(&nbsp;0.&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v.putProperty(&nbsp;QDataSet.BUNDLE_0,&nbsp;bds&nbsp;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;v;`  
`&nbsp;}`

This is slightly extended to simplify implementations and allow for more
efficient use when multiple invocations will be made:

`&nbsp;interface&nbsp;QFunction&nbsp;{`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;value(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;&nbsp;//`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;values(&nbsp;QDataSet&nbsp;in&nbsp;);&nbsp;&nbsp;//&nbsp;rank&nbsp;2&nbsp;input&nbsp;and&nbsp;rank&nbsp;2&nbsp;output.`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;exampleInput();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;`  
`&nbsp;&nbsp;&nbsp;QDataSet&nbsp;exampleOutput();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;call&nbsp;this&nbsp;when&nbsp;you&nbsp;just&nbsp;need&nbsp;the&nbsp;output.`  
`&nbsp;}`

Note that implementations of a QFunction may simply check the BUNDLE\_0
property has not changed to know that none of the properties have
changed.

Here is how QDataSet properties are interpreted in this case:

`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;discover&nbsp;an&nbsp;example&nbsp;input.&nbsp;&nbsp;Result&nbsp;is&nbsp;a&nbsp;rank&nbsp;1&nbsp;bundle&nbsp;QDataSet.`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;QFunction&nbsp;ff=&nbsp;TestFunction();`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;ff.exampleInput().length();&nbsp;&nbsp;//&nbsp;how&nbsp;many&nbsp;parameters&nbsp;the&nbsp;function&nbsp;takes`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;QDataSet&nbsp;bds=&nbsp;ff.exampleInput().property(&nbsp;QDataSet.BUNDLE_0&nbsp;);&nbsp;&nbsp;//&nbsp;get&nbsp;the&nbsp;bundle&nbsp;descriptor`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;;&nbsp;to&nbsp;discover&nbsp;properties&nbsp;of&nbsp;the&nbsp;first&nbsp;(0th)&nbsp;parameter:`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.UNITS&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;function&nbsp;should&nbsp;handle&nbsp;convertible&nbsp;units&nbsp;(e.g.&nbsp;TimeAxes&nbsp;Ephemeris).`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.VALID_MIN&nbsp;)&nbsp;&nbsp;&nbsp;//&nbsp;absolute&nbsp;limits&nbsp;of&nbsp;domain&nbsp;of&nbsp;the&nbsp;function`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.VALID_MAX&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.TYPICAL_MIN&nbsp;)&nbsp;//&nbsp;domain&nbsp;of&nbsp;the&nbsp;function&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.TYPICAL_MAX&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.CADENCE&nbsp;)&nbsp;//&nbsp;granularity&nbsp;of&nbsp;the&nbsp;function&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;bds.slice(0).property(&nbsp;QDataSet.LABEL&nbsp;)&nbsp;&nbsp;&nbsp;//&nbsp;label&nbsp;for&nbsp;the&nbsp;parameter`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;slice(0)&nbsp;is&nbsp;the&nbsp;first&nbsp;argument,&nbsp;slice(1)&nbsp;would&nbsp;be&nbsp;the&nbsp;second,&nbsp;etc.`  
`&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;This&nbsp;would&nbsp;be&nbsp;a&nbsp;bundle.`

# Rank handling

QFunctions have two methods: value() and values(). `value` always takes
a rank 1 bundle. Even if this is just one parameter, then this must be a
bundle of the one parameter. `values` is always a rank 2. The class
AbstractQFunction is intended to simply writing QFunctions by
implementing a values method that calls the value method for each input
of the rank 2 array. This allows the QFunctions to be implemented more
efficiently when a lookup must be done before a result can be formed.
For example, at the Plasma Wave group, we implement functions by posting
the input to a server and then returning the result.

