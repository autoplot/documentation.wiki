# Purpose

Define metadata to go into PNG files.

# Introduction

At the September 2011 MMS meeting, we were talking about agreeing on a
standard for storing additional information within png files so that
plots can be recreated and nice thin clients written. This would include
for example, plot coordinates on the page. Javascript could then look at
this metadata and calculate new plot requests. Autoplot might also put
in metadata describing the location of the vap file that produced the
image.

# Proposed format

We would have separate "chunks" of data for each purpose. For example,
the plot coordinates and titles for each plotted image would be
contained in XML that is in one chunk, and Autoplot might store a
reference to a vap in another chunk, and someone else could throw the
data into another chunk.

## Possible chunk names

XML chunks have four-character codes that identify them. Within these
for bytes, the upper case bit has special meanings described in
<http://www.w3.org/TR/PNG-Structure.html#Chunk-naming-conventions>. So
maybe these chunks would be used:

`xfrm&nbsp;&nbsp;axis&nbsp;transformations&nbsp;in&nbsp;XML&nbsp;document.&nbsp;&nbsp;This&nbsp;would&nbsp;have&nbsp;a&nbsp;set&nbsp;of&nbsp;pixels&nbsp;rectangles&nbsp;and&nbsp;data&nbsp;coordinates,&nbsp;one&nbsp;for&nbsp;each&nbsp;plot.&nbsp;&nbsp;This&nbsp;should&nbsp;also&nbsp;contain&nbsp;the&nbsp;absolute&nbsp;size&nbsp;of&nbsp;the&nbsp;plot&nbsp;in&nbsp;case&nbsp;it&nbsp;is&nbsp;resized.`  
`vapx&nbsp;&nbsp;a&nbsp;reference&nbsp;to&nbsp;an&nbsp;autoplot&nbsp;.vap&nbsp;file&nbsp;that&nbsp;produced&nbsp;the&nbsp;image.&nbsp;&nbsp;This&nbsp;may&nbsp;be&nbsp;a&nbsp;relative&nbsp;reference,&nbsp;relative&nbsp;to&nbsp;the&nbsp;png&nbsp;file.`

## xfrm chunk

This would be an xml document, with nodes something like the following.
Note only one canvas/plot node would be required containing an xaxis and
yaxis with imin, imax, min and max.

`canvas/title&nbsp;&nbsp;&nbsp;&nbsp;`  
`canvas/plot/title&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;optional&nbsp;title`  
`canvas/plot/id&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;optional&nbsp;ID&nbsp;string`  
`canvas/plot/xaxis/label&nbsp;&nbsp;optional&nbsp;label`  
`canvas/plot/xaxis/min&nbsp;&nbsp;&nbsp;&nbsp;required&nbsp;data&nbsp;minimum`  
`canvas/plot/xaxis/max&nbsp;&nbsp;&nbsp;&nbsp;required&nbsp;data&nbsp;maximum`  
`canvas/plot/xaxis/imin&nbsp;&nbsp;&nbsp;required&nbsp;pixel&nbsp;minimum,&nbsp;top-left&nbsp;is&nbsp;[0,0]`  
`canvas/plot/xaxis/imax&nbsp;&nbsp;&nbsp;required&nbsp;pixel&nbsp;maximum`  
`canvas/plot/xaxis/units&nbsp;&nbsp;optional&nbsp;units&nbsp;string`  
`canvas/plot/xaxis/log&nbsp;&nbsp;&nbsp;&nbsp;optional&nbsp;log&nbsp;flag.&nbsp;&nbsp;log=&quot;False&quot;&nbsp;if&nbsp;not&nbsp;specified.`  
`canvas/plot/xaxis/flipped&nbsp;&nbsp;optional&nbsp;flag&nbsp;(True/False)&nbsp;indicating&nbsp;the&nbsp;axis&nbsp;is&nbsp;flipped.`  
`canvas/plot/yaxis/label&nbsp;&nbsp;optional&nbsp;label`  
`canvas/plot/yaxis/min&nbsp;&nbsp;&nbsp;&nbsp;required&nbsp;data&nbsp;minimum`  
`canvas/plot/yaxis/max&nbsp;&nbsp;&nbsp;&nbsp;required&nbsp;data&nbsp;maximum`  
`canvas/plot/yaxis/imin&nbsp;&nbsp;&nbsp;required&nbsp;pixel&nbsp;minimum,&nbsp;top-left&nbsp;is&nbsp;[0,0]`  
`canvas/plot/yaxis/imax&nbsp;&nbsp;&nbsp;required&nbsp;pixel&nbsp;maximum`  
`canvas/plot/yaxis/units&nbsp;&nbsp;optional&nbsp;units&nbsp;string`  
`canvas/plot/yaxis/log&nbsp;&nbsp;&nbsp;&nbsp;optional&nbsp;log&nbsp;flag.&nbsp;&nbsp;log=&quot;False&quot;&nbsp;if&nbsp;not&nbsp;specified.`  
`canvas/plot/yaxis/flipped&nbsp;&nbsp;optional&nbsp;flag&nbsp;(True/False)&nbsp;indicating&nbsp;the&nbsp;axis&nbsp;is&nbsp;flipped.`  
`canvas/width&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pixel&nbsp;width&nbsp;of&nbsp;the&nbsp;canvas.&nbsp;&nbsp;Note&nbsp;if&nbsp;the&nbsp;image&nbsp;is&nbsp;resized,&nbsp;then&nbsp;this&nbsp;will&nbsp;be&nbsp;different&nbsp;than&nbsp;the&nbsp;image.&nbsp;&nbsp;This&nbsp;is&nbsp;only&nbsp;available&nbsp;to&nbsp;scale&nbsp;the&nbsp;image.`  
`canvas/height&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pixel&nbsp;height&nbsp;of&nbsp;the&nbsp;canvas.&nbsp;&nbsp;Note&nbsp;normalized&nbsp;coordinates&nbsp;might&nbsp;be&nbsp;a&nbsp;better&nbsp;way&nbsp;to&nbsp;support&nbsp;this.`  
`canvas/text[*]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;other&nbsp;text&nbsp;in&nbsp;the&nbsp;canvas,&nbsp;meant&nbsp;to&nbsp;allow&nbsp;for&nbsp;searching.`

## First Implementation (Feb 2012)

A first implementation was in the code and pngs encoded with the das2
library would include the data. This JSON tree was significantly
different from the spec above. As far as I know, no one used this data.
It featured:

  - There's no special chunk type, and instead there is a tEXt block
    with "plotInfo" as the label.
  - a default plot that was the tallest of all the plots.
  - an array of all plots
  - UTC units for time. ISO8601 encoded times, of course.
  - all tags are required.

## Second Implementation (July 2013)

The second implementation changed things quite a bit, and I'm changing
things again before this gets into production. Note:

  - default plot is dropped. It's confusing, redundant, and it's not
    hard to simply say "plots\[0\]" and have a singleton list for other
    plotting systems.
  - top/bottom left/right are used to remove confusion and to
    acknowledge we first want to identify boundary.
  - support for flipped axes is dropped for now. This doesn't happen
    often and can be added later.
  - optional z-axis colorbars are supported by locating the colorbar
    which could be used to identify Z data value from color. This is
    also included because the Z-axis units are often important and
    should be searchable.
  - camelCase is used instead of underscores to improve readability in
    javascript.

## Final Implementation

  - tTXt node used to store the data.
  - keyword=plotInfo value=JSON
  - Example one-plot JSON looks like:

`&nbsp;{&nbsp;&quot;size&quot;:[722,595],`  
`&nbsp;&nbsp;&nbsp;&quot;numberOfPlots&quot;:1,`  
`&nbsp;&nbsp;&nbsp;&quot;plots&quot;:&nbsp;[&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;title&quot;:&quot;Ephem&nbsp;for&nbsp;Balloons,&nbsp;Radius&nbsp;is&nbsp;L,&nbsp;MLT=0&nbsp;---&gt;&quot;,&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;xaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;&quot;,&nbsp;&quot;min&quot;:-10.0,&nbsp;&quot;max&quot;:10.0,&nbsp;&quot;left&quot;:84,&nbsp;&quot;right&quot;:638,&nbsp;&quot;type&quot;:&quot;lin&quot;,&nbsp;&quot;units&quot;:&quot;&quot;&nbsp;},`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;yaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;&quot;,&nbsp;&quot;min&quot;:-10.379172566142076,&nbsp;&quot;max&quot;:9.620827433857922,&nbsp;&quot;top&quot;:48,&nbsp;&quot;bottom&quot;:535,&nbsp;&quot;type&quot;:&quot;lin&quot;,&nbsp;&quot;units&quot;:&quot;&quot;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;}&nbsp;]`  
`&nbsp;}`

  - And here's one with a time axis, which uses ISO8601 times:

`&nbsp;{&nbsp;&quot;size&quot;:[722,642],`  
`&nbsp;&nbsp;&nbsp;&quot;numberOfPlots&quot;:1,`  
`&nbsp;&nbsp;&nbsp;&quot;plots&quot;:&nbsp;[`  
`&nbsp;&nbsp;&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;title&quot;:&quot;POLAR/HYD&nbsp;&nbsp;Electron&nbsp;Differential&nbsp;Energy&nbsp;Flux&quot;,&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;xaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;&quot;,&nbsp;&quot;min&quot;:&quot;2000-01-09T18:00:00.000Z&quot;,&nbsp;&quot;max&quot;:&quot;2000-01-10T00:00:00.000Z&quot;,&nbsp;&quot;left&quot;:78,&nbsp;&quot;right&quot;:644,&nbsp;&quot;type&quot;:&quot;lin&quot;,&nbsp;&quot;units&quot;:&quot;UTC&quot;&nbsp;},`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;yaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;Electron&nbsp;Diff.&nbsp;Energy&nbsp;Flux&nbsp;(1/(cm^2-s-sr))&quot;,&nbsp;&quot;min&quot;:18797.0,&nbsp;&quot;max&quot;:1.8797E7,&nbsp;&quot;top&quot;:52,&nbsp;&quot;bottom&quot;:590,&nbsp;&quot;type&quot;:&quot;log&quot;,&nbsp;&quot;units&quot;:&quot;1/(cm^2-s-sr)&quot;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;}`  
`&nbsp;]}`

## Demonstration Applications

### Autoplot Thin Client Demo

This uses the rich ascii to interpret mouse gestures on the client side.
For example, shift-click on:

<https://jfaden.net/AutoplotServlet/thin/zoom/demo.jsp?uri=vap%2Bhapi%3Ahttps%3A%2F%2Fjfaden.net%2FHapiServerDemo%2Fhapi%3Fid%3DpoolTemperature%26timerange%3D2020-08-20%2FP2D>

and click on the image. The x and y position of the click is reported
below the "Reset" button. Now drag out a box, and the x-axis range will
be used to reset the x axis before another data load.

### Autoplot PNG Walk Tool

Users will be able to pick off points from plots generated by Autoplot
and any code that includes this metadata.

