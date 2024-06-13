Audience: Developers and science teams

Purpose: Define Rich PNG standard

# Introduction

Png image files have the interesting feature that additional metadata
can be buried inside them. For example, we identify images produced by
Autoplot as having Software=Autoplot. We also embed metadata about the
plot and axis information, so that future programs can better utilize
the images. For example, the unix grep command can be used to look for
strings within axis labels, and the thin client uses this metadata to
interpret mouse gestures. We call this richPng, and the hope is that
other image producers and consumers might adopt this standard as well.

# RichPNG Standard

Each png file block has a type, and one with type text (tEXt) is added
with the keyword "plotInfo" and is equal to a JSON block with the
following scheme:

`{&nbsp;'size':[640,480],&nbsp;'numberOfPlots':2,&nbsp;'plots':&nbsp;[...]&nbsp;}`

The plots node is an array of:

`{&nbsp;'title':'the&nbsp;title',&nbsp;'xaxis':&nbsp;{&nbsp;...&nbsp;},&nbsp;'yaxis':&nbsp;{&nbsp;...&nbsp;}&nbsp;}`

with the yaxis, for example:

`{&nbsp;'label':'B-field',&nbsp;'min':0.1,&nbsp;'max':100,&nbsp;'type':'log',&nbsp;'units':'nT',&nbsp;'top':78,&nbsp;'bottom':644&nbsp;}`

and the xaxis, for example:

`{&nbsp;'label':'delay',&nbsp;'min':0,&nbsp;'max':10,&nbsp;'type':'lin',&nbsp;'units':'nT',&nbsp;'left':78,&nbsp;'right':644&nbsp;}`

You can also have UTC times encoded in ISO8601:

`{&nbsp;'label':'Epoch',&nbsp;'min':'2013-01-01T00:00Z',&nbsp;'max':'2013-01-02T00:00Z',&nbsp;'type':'lin',&nbsp;'units':'UTC',&nbsp;'left':78,&nbsp;'right':644&nbsp;}`

# Examples

For the image here (click to download),

![product\_20140102.png](product_20140102.png "product_20140102.png")

there's the JSON block "plotInfo" within:

`{&nbsp;&quot;size&quot;:[722,639],`  
`&nbsp;&nbsp;&quot;numberOfPlots&quot;:1,`  
`&nbsp;&nbsp;&quot;plots&quot;:&nbsp;[`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;title&quot;:&quot;AC/MFI&nbsp;&nbsp;[PRELIMINARY&nbsp;VALUES&nbsp;-&nbsp;BROWSE&nbsp;USE&nbsp;ONLY]&nbsp;B-field&nbsp;magnitude&quot;,&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;xaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;&quot;,&nbsp;&quot;min&quot;:&quot;2014-01-02T00:00:00.000Z&quot;,&nbsp;&quot;max&quot;:&quot;2014-01-03T00:00:00.000Z&quot;,&nbsp;&quot;left&quot;:78,&nbsp;&quot;right&quot;:644,&nbsp;&quot;type&quot;:&quot;lin&quot;,&nbsp;&quot;units&quot;:&quot;UTC&quot;&nbsp;},`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;yaxis&quot;:&nbsp;{&nbsp;&quot;label&quot;:&quot;[PRELIM]&nbsp;&lt;|B|&gt;&nbsp;(nT)&quot;,&nbsp;&quot;min&quot;:4.440892098500626E-16,&nbsp;&quot;max&quot;:8.9,&nbsp;&quot;top&quot;:52,&nbsp;&quot;bottom&quot;:587,&nbsp;&quot;type&quot;:&quot;lin&quot;,&nbsp;&quot;units&quot;:&quot;nT&quot;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}`  
`&nbsp;&nbsp;]`  
`}`

Try:

``` 
 unix> wget -N http://autoplot.org/wiki/images/product_20140102.png
 2015-12-10 05:53:29 (583 KB/s) - &lsquo;product_20140102.png&rsquo; saved [34667/34667]
 unix> strings product_20140102.png | grep "AC/MFI" 
     "title":"AC/MFI  [PRELIMINARY VALUES - BROWSE USE ONLY] B-field magnitude", 
```

# Example Applications

  - Autoplot Thin Client
  - grep for image labels
  - verify axis settings for a large set of png files.
  - Autoplot PNGWalk Tool allows digitizing (clicking on plot will print
    coordinates at the bottom of the GUI).
  - Autoplot ImageDataSource allows plots to be grabbed from images
    (http://autoplot.org/wiki/images/product\_20140102.png?plotInfo=0),
    rendering with correct axes to allow for overplots.

# Unresolved

What happens with this is vaguely defined:

  - Inverted axes
  - colorbar labels
  - timerange node. timeranges are so ubiquitous in our field that it
    would be useful to allow the plot timerange to be easily found at
    the root JSON node.

# To be done

  - make insert Rich PNG Metadata routines for Java, IDL, and Matlab
  - Figure out how to insert metadata into PDF as well.
  - define convention for decorating existing images, for example have
    ".richpng" file alongside the original.
  - a JSON schema should be written to describe the format.

