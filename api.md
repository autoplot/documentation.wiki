# Parameters

## Common

  - **uri** an Autoplot URI or a vap file.
  - **timeRange** is the time range displayed. Note that the speparator
    is used to indicate if the end date is inclusive or exclusive:
    `2001-01-01/2001-01-02` means the end date is before 2001-01-02,
    `2001-01-01 to 2001-01-02` means the end date is before 2001-01-02,
    and `2001-01-01 through 2001-01-02` means the end date is before
    2001-01-03. Most ISO8601 forms can be used, so for example
    `2001-01-01T00:00/08:00` will show the first eight hours of the day,
    as does `2001-01-01T00:00/PT8H`. In addition, to support updating or
    near-real-time displays, the special keyword "now" refers to the
    current time, so `P10D/now` refers to the ten-day interval ending at
    the current time when the timeRange was parsed. See also [Time
    Parsing and
    Formatting](help#Time_Parsing_%2f_Formatting "wikilink").
  - **dataSetURL** controls the initial URL displayed. Note
    "<about:plugins>" and "<about:autoplot>" are supported and useful
    for debugging.
  - **column** controls the horizontal layout. Syntax is `L%+S,R%+S`,
    for example `0%+5em,100%-10em` See
    [help\#layout](help#layout "wikilink"). Use will allow for a stack
    of images created with the API with the same time axis to be aligned
    properly.
  - **row** controls the vertical layout. Syntax is `T%+S,B%+S`, for
    example `0%+2em,100%-7em` See
    [help\#layout](help#layout "wikilink").
  - **autolayout** automatically adjust the row and column to avoid
    clipping labels.
  - **font** is the font to use on the system. This must identify a font
    on the client's desktop, so good choices are generic, e.g.,
    "sans-16"
  - **renderType** explicitly specifies how the data should be rendered
      - scatter draws the data as a scatter plot
      - series connects the plot symbols
      - stairstep (used to be histogram) draws a stepped line to
        indicate the sample interval
      - fillToZero (used to be fill\_to\_zero) draws a stairstep and
        fills to the reference line when renderType=fillToZero.
      - spectrogram renders the data as a spectrogram with bilinear
        interpolation. Note if the data is not suited for this, nothing
        will be done.
      - nnSpectrogram renders the data as a spectrogram with nearest
        neighbor interpolation. Note if the data is not suited for this,
        nothing will be done.
      - hugeScatter uses a faster rendering method that can handle
        millions of points. "series" and "scatter" becomes inefficient
        with more than \~40,000 points.
  - **color** specifies the plot symbol and symbol connector color in
    \#rrbbgg format. Specify multiple componet colors with a comma
    separated list.
  - **fillColor** specifies the color in \#rrbbgg format used to fill to
    the reference. Specify multiple componet colors with a comma
    separated list.
  - **foregroundColor** is the color of the axis and labels in \#rrbbgg
    format
  - **backgroundColor** is the color of the drawing canvas background.
    (Use \#rrbbgg or none for transparent)
  - **plot.title** the title for the single panel plot.
  - **plot.{x,y,z}axis.label** the label for the x, y, or z (colorbar)
    axis.
  - **plot.{x,y,z}axis.range** the range for the x, y, or z (colorbar)
    axis. e.g. "2000-02-01 to 2000-02-15" or "200 to 800". With the
    servlet, `+` should be used in URLs instead of spaces.
  - **plot.{x,y,z}axis.log** scale type for x axis. "true" indicates use
    a log axis
  - **plot.{x,y,z}axis.drawTickLabels** "true" indicates draw labels.
    This is the default.

## Applet-only

The applet mode is not supported.

{{\#lsth:applet\_guide|Parameters}}

## Servlet-only

{{\#lsth:servlet\_guide|Parameters}}

## AutoplotServer command line

There's support for a command line server, intended to support CGI-BIN
services and other applications. It has a subset of the common
interface:

`UNIX&gt;&nbsp;wget&nbsp;-N&nbsp;`&lt;http://autoplot.org/latest/autoplot.jar&gt;  
`UNIX&gt;&nbsp;java&nbsp;-cp&nbsp;~/autoplot.jar&nbsp;org.autoplot.AutoplotServer&nbsp;--help`  
`org.autoplot.AutoplotServer&nbsp;20180726`  
`Usage:&nbsp;AutoplotServer&nbsp;`  
`&nbsp;&nbsp;-u,&nbsp;--uri=&nbsp;&nbsp;&nbsp;URI&nbsp;to&nbsp;plot,&nbsp;or&nbsp;if&nbsp;.vap&nbsp;then&nbsp;rescale&nbsp;to&nbsp;width&nbsp;and&nbsp;height&nbsp;`  
`&nbsp;&nbsp;-v,&nbsp;--vap=&nbsp;&nbsp;&nbsp;VAP&nbsp;to&nbsp;plot&nbsp;without&nbsp;scaling.&nbsp;`  
`&nbsp;&nbsp;-w,&nbsp;--width=&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;width&nbsp;of&nbsp;result&nbsp;(default=700)&nbsp;`  
`&nbsp;&nbsp;-h,&nbsp;--height=&nbsp;&nbsp;&nbsp;&nbsp;height&nbsp;of&nbsp;result&nbsp;(default=400)&nbsp;`  
`&nbsp;&nbsp;-a,&nbsp;--canvas.aspect=&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;aspect&nbsp;ratio&nbsp;`  
`&nbsp;&nbsp;-f,&nbsp;--format=&nbsp;&nbsp;&nbsp;&nbsp;output&nbsp;format&nbsp;png&nbsp;or&nbsp;pdf&nbsp;(default=png)&nbsp;`  
`&nbsp;&nbsp;-o,&nbsp;--outfile=&nbsp;&nbsp;&nbsp;output&nbsp;filename&nbsp;or&nbsp;-&nbsp;`  
`&nbsp;&nbsp;-r,&nbsp;--timeRange=&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;set&nbsp;this&nbsp;to&nbsp;the&nbsp;timerange,&nbsp;instead&nbsp;of&nbsp;the&nbsp;range&nbsp;within&nbsp;the&nbsp;vap&nbsp;`  
`&nbsp;&nbsp;--enableResponseMonitor&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;monitor&nbsp;the&nbsp;event&nbsp;thread&nbsp;for&nbsp;long&nbsp;unresponsive&nbsp;pauses`  
`&nbsp;&nbsp;-z,&nbsp;--noexit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;don't&nbsp;exit&nbsp;after&nbsp;running,&nbsp;for&nbsp;use&nbsp;with&nbsp;scripts.`  
`&nbsp;&nbsp;-q,&nbsp;--nomessages&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;don't&nbsp;show&nbsp;message&nbsp;bubbles.`  
`&nbsp;&nbsp;--autorange&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;autorange&nbsp;the&nbsp;Y&nbsp;and&nbsp;Z&nbsp;axes&nbsp;of&nbsp;each&nbsp;plot&nbsp;in&nbsp;the&nbsp;vap`  
`&nbsp;&nbsp;--autorangeFlags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;autorange&nbsp;the&nbsp;Y&nbsp;and&nbsp;Z&nbsp;axes&nbsp;of&nbsp;each&nbsp;plot&nbsp;where&nbsp;the&nbsp;autorange&nbsp;flag&nbsp;is&nbsp;set&nbsp;in&nbsp;the&nbsp;vap`  
`&nbsp;&nbsp;--rescaleFonts&nbsp;&nbsp;&nbsp;when&nbsp;the&nbsp;.vap&nbsp;is&nbsp;rescaled,&nbsp;also&nbsp;scale&nbsp;the&nbsp;fonts`  
`UNIX&gt;&nbsp;java&nbsp;-cp&nbsp;~/autoplot.jar&nbsp;org.autoplot.AutoplotServer&nbsp;-u&nbsp;'`&lt;http://autoplot.org/data/autoplot.cdf?BGSEc&gt;`'&nbsp;-o&nbsp;image.png`

# Methods

## Applet

{{\#lsth:applet\_guide|Methods}}

## WebStart

The webstart server serves JNLP files which configure Autoplot to run in
a number of different ways. {{\#lsth:webstart\_guide|Basic}}

