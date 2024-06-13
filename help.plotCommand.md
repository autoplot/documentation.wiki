Audience: Scientists using Jython scripting

Purpose: Describe usage of the Jython plot command.

# Introduction

The plot command is the script analog to the green play button, putting
data on to the plot. Its controls are similar to that of IDL, but
because plots and plotElements are two separate things, differences
show.

# Basic Usage

`plot(&nbsp;URI,&nbsp;title='My&nbsp;Plot'&nbsp;)&nbsp;&nbsp;`

replaces the first data source with the data from the URI, possibly
setting up Time Series Browse so other time ranges will be loaded. Or

`plot(&nbsp;pos,&nbsp;URI,&nbsp;title='Second&nbsp;Plot'&nbsp;)`

where pos is the *data* position, which with typical use is also the
plot position, with 0 being the top-most plot.

## namedParams

All of these are optional, and may have no effect for a particular
render type:

`*&nbsp;`**`color`**`&nbsp;named&nbsp;color,&nbsp;RBG&nbsp;value,&nbsp;or&nbsp;Color&nbsp;enumeration.&nbsp;&nbsp;Examples&nbsp;include&nbsp;'DarkRed',&nbsp;'0x00FF00',&nbsp;and&nbsp;Color.GREEN.`  
`*&nbsp;`**`symbolSize`**`&nbsp;the&nbsp;size&nbsp;of&nbsp;the&nbsp;symbols,&nbsp;in&nbsp;pixels&nbsp;roughly,&nbsp;of&nbsp;the&nbsp;symbols.`  
`*&nbsp;`**`lineThick`**`&nbsp;the&nbsp;thickness&nbsp;of&nbsp;the&nbsp;connecting&nbsp;lines,&nbsp;in&nbsp;pixels.`  
`*&nbsp;`**`lineStyle`**`&nbsp;enumeration&nbsp;of&nbsp;values,&nbsp;one&nbsp;of:&nbsp;solid,none,dotfine,dashfine`  
`*&nbsp;`**`symbol`**`&nbsp;the&nbsp;plot&nbsp;symbol,&nbsp;one&nbsp;of:&nbsp;dots&nbsp;triangles&nbsp;cross`  
`*&nbsp;`**`symbolFill`**`&nbsp;the&nbsp;method&nbsp;for&nbsp;filling&nbsp;or&nbsp;not&nbsp;filling&nbsp;the&nbsp;symbol&nbsp;center,&nbsp;one&nbsp;of&nbsp;'none',&nbsp;'solid',&nbsp;or&nbsp;'outline'.&nbsp;(Note&nbsp;this&nbsp;is&nbsp;not&nbsp;saved&nbsp;in&nbsp;.vap&nbsp;files.)`  
`*&nbsp;`**`legendLabel`**`&nbsp;label&nbsp;for&nbsp;the&nbsp;legend&nbsp;box.`  
`*&nbsp;`**`title`**`&nbsp;title&nbsp;for&nbsp;the&nbsp;plot`  
`*&nbsp;`**`[xyz]title`**`&nbsp;&nbsp;axis&nbsp;labels.`  
`*&nbsp;`**`[xyz]range`**`&nbsp;&nbsp;axis&nbsp;ranges,&nbsp;e.g.&nbsp;'0&nbsp;to&nbsp;50'&nbsp;or&nbsp;'2016-01-01'`  
`*&nbsp;`**`[xyz]tickValues`**`&nbsp;&nbsp;values&nbsp;to&nbsp;use&nbsp;for&nbsp;tick&nbsp;positions.&nbsp;&nbsp;Use&nbsp;array&nbsp;of&nbsp;strings&nbsp;for&nbsp;times.`  
`*&nbsp;`**`[xyz]autoRangeHints`**`&nbsp;`  
`*&nbsp;'''[xy]scale&nbsp;&nbsp;data-to-pixel&nbsp;ratio.`  
`*&nbsp;`**`renderType`**`&nbsp;explicitly&nbsp;sets&nbsp;the&nbsp;renderType,&nbsp;to&nbsp;one&nbsp;of&nbsp;the&nbsp;values:&nbsp;scatter,&nbsp;colorScatter,&nbsp;series,&nbsp;nnSpectrogram,&nbsp;spectrogram,&nbsp;contour,&nbsp;fillToZero,&nbsp;stairSteps,&nbsp;hugeScatter,&nbsp;polar,&nbsp;bounds,&nbsp;digital,&nbsp;stackedHistogram`  
`*&nbsp;`**`xpos`**`&nbsp;override&nbsp;horizontal&nbsp;position&nbsp;of&nbsp;plot,&nbsp;eg.&nbsp;'50%+1em,100%-2em'`  
`*&nbsp;`**`ypos`**`&nbsp;override&nbsp;vertical&nbsp;position&nbsp;of&nbsp;plot,&nbsp;eg.&nbsp;'0%+1em,25%-2em',&nbsp;0&nbsp;is&nbsp;top`  
`*&nbsp;`**`row`**`&nbsp;the&nbsp;row&nbsp;or&nbsp;rowId&nbsp;of&nbsp;the&nbsp;row&nbsp;to&nbsp;use.`  
`*&nbsp;`**`column`**`&nbsp;the&nbsp;column&nbsp;or&nbsp;columnId&nbsp;of&nbsp;the&nbsp;column&nbsp;to&nbsp;use.`  
`*&nbsp;`**`[xy]drawTickLabels`**`&nbsp;False&nbsp;turns&nbsp;off&nbsp;the&nbsp;x&nbsp;or&nbsp;y&nbsp;tick&nbsp;labels&nbsp;for&nbsp;the&nbsp;plot`

NOTE: arguments should be flexible, so findgen(5) can be used as well as
\[0,1,2,3,4\], and timegen('2018-001T00:00Z','24hr',3) instead of
\['2018-001T00:00Z','2018-002T00:00Z','2018-003T00:00Z'\], and Color.RED
as well as 'Red' and 0xFF0000.

### color

Color can be a Java color object (Color.GREEN), or a string which can be
converted into a color. Examples include:

**`'DarkRed`**`'&nbsp;X11&nbsp;color&nbsp;names&nbsp;are&nbsp;resolved.&nbsp;&nbsp;See&nbsp;`&lt;https://en.wikipedia.org/wiki/X11_color_names&gt;`,&nbsp;and&nbsp;note&nbsp;spaces&nbsp;should&nbsp;be&nbsp;removed&nbsp;from&nbsp;names.`  
**`'0x00FF00`**`'&nbsp;RGB&nbsp;colors&nbsp;specified&nbsp;in&nbsp;hex.`  
**`'0xA000FF00`**`'&nbsp;ARGB,&nbsp;where&nbsp;A&nbsp;is&nbsp;the&nbsp;&quot;alpha&quot;&nbsp;or&nbsp;transarency,&nbsp;channel,&nbsp;where&nbsp;0&nbsp;is&nbsp;completely&nbsp;invisible&nbsp;and&nbsp;255&nbsp;(FF)&nbsp;is&nbsp;completely&nbsp;opaque.`  
**`Color.RED`**`&nbsp;Java&nbsp;color&nbsp;object.`

### renderType

The string name for the render type to be used for this data. Examples
include:

  - scatter
  - colorScatter
  - series
  - nnSpectrogram
  - spectrogram
  - contour
  - fillToZero
  - stairSteps
  - hugeScatter
  - polar
  - bounds
  - digital
  - stackedHistogram

See <http://autoplot.org/developer.renderTypes>

### xpos,column

xpos and column are two names for the same thing, the column that
specifies the location of the plot. When this is a position string like
"10%,90%" a column is found with this position, and if not found one is
added. Note a plot can be used here as well.

### ypos,row

ypos and row are like the xpos and column named parameters, but for
vertical positioning.

### rightAxisOf

This is another plot for which this should be the right axis (opposite
the default left), where a second plot is added so that the right and
left plots can be controlled independently.

# Advanced Usage

(plot,plotElement) = plot( 1, 'vap+inline:ripples(400)' )

plot is the plot containing the plot element. The "1" first argument
refers to dom.dataSourceFilters\[1\] .

