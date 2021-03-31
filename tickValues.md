The axes have the property "tickValues" which when non-empty control the position of ticks.  This has the form 
&lt;majorSpec&gt;/&lt;minorSpec&gt;, so a description of the major ticks then followed by the minor.  These
specifications can be a simple list of axis locations, or a spacing.  For linear axes, a plus (+) is used with 
the spacing, and for log axes an asterisk times (*) is used.  When the slash (/) 
and here are some examples:

* +20  major ticks every 20 units.
* +20/5 major ticks every 20 units, with 5 minor divisions.
* *100 major ticks every two decades
* 20,30,40,50  ticks at these locations.
