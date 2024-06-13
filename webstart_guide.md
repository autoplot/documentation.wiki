A [JNLP](http://en.wikipedia.org/wiki/Java_Web_Start) file (Java Network
Launching Protocol) is an XML file that is used to allow a user to
automatically start a Java program by selecting a link in a web browser.
The program will be downloaded and installed if it has not been
previously installed or if an update is required.

The best way to create Autoplot JNLP files is to use our web service
described on this page. (Server-side code is maintained in repository at
in directory `VirboAutoplot/src/external`).

The web service allows links to be created that cause Autoplot to launch
in a certain configuration. For example, if the following link is placed
on a web page

<http://autoplot.org/autoplot.jnlp?http://autoplot.org/data/autoplot.xml?BGSM>

and clicked, Autoplot will open and render the URI

<http://autoplot.org/data/autoplot.xml?BGSM>

# Basic

&lt;http://autoplot.org/autoplot.jnlp&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
&lt;http://autoplot.org/autoplot.jnlp?URI&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
<http://autoplot.org/autoplot.jnlp?open=URI>  
&lt;http://autoplot.org/autoplot.jnlp?version=VERSION&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
&lt;http://autoplot.org/autoplot.jnlp?version=VERSION&amp;URI&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
<http://autoplot.org/autoplot.jnlp?version=VERSION&open=URI>

&lt;http://autoplot.org/autoplot.jnlp?uri=URI&gt;`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(deprecated)`  
&lt;http://autoplot.org/autoplot.jnlp?version=VERSION&amp;uri=URI&gt;`&nbsp;&nbsp;&nbsp;(deprecated)`

where `URI` is the full URI to be placed in the address bar when
Autoplot starts and `VERSION` is any directory listed at
<http://autoplot.org/jnlp>. See
[Main\_Page\#Formats\_Read](Main_Page#Formats_Read "wikilink") and below
for example links. Each time a link is clicked a new instance of
Autoplot is started. (Eventually there will be an option to allow the
user to click a link and have the URI plotted above, below, or over an
existing plot if Autoplot is already running.)

**Examples**

  - <http://autoplot.org/autoplot.jnlp?http://autoplot.org/data/autoplot.xml?BGSM>
  - <http://autoplot.org/autoplot.jnlp?open=http://autoplot.org/data/autoplot.cdf?BGSM>
  - <http://autoplot.org/autoplot.jnlp?version=v2013a_8&http://autoplot.org/data/autoplot.cdf?BGSM>
  - <http://autoplot.org/autoplot.jnlp?version=v2013b_1&http://autoplot.org/data/autoplot.cdf?BGSM>
  - <http://autoplot.org/autoplot.jnlp?version=latest&open=http://autoplot.org/data/autoplot.cdf?BGSM>

# Advanced

A jnlp file may be requested that will launch Autoplot in a manner that
is identical to as if it were started from the command line with any of
the available command line options. The arguments for the service are
the same as the long form of the command line options. For example,

`wget&nbsp;-O&nbsp;-&nbsp;&quot;`&lt;http://autoplot.org/autoplot.jnlp?main-class=org.autoplot.pngwalk.PngWalkTool1&amp;nativeLAF=true&amp;qualityControl=true&gt;`&quot;&nbsp;&gt;&nbsp;auto.jnlp`  
`javaws&nbsp;auto.jnlp`

is the same as

`wget&nbsp;`&lt;http://autoplot.org/jnlp/latest/autoplot.jar&gt;  
`java&nbsp;-cp&nbsp;autoplot.jar&nbsp;org.autoplot.pngwalk.PngWalkTool1&nbsp;--nativeLAF=true&nbsp;--qualityControl=true`

## Memory Limits

By default all the .jnlp files specify a 1G memory limit for Autoplot.
This is proving to be quite limiting, and to ease this you can now
request a JNLP file with a larger memory allowance:

`wget&nbsp;-O&nbsp;-&nbsp;&quot;`&lt;http://autoplot.org/autoplot.jnlp?max-heap-size=4G&gt;`&quot;&nbsp;&gt;&nbsp;auto.jnlp`

Note that some platforms, specifically Windows XP, don't allow more
memory than the default 1024K, so please realize that products made on a
larger Autoplot may not be usable elsewhere.

Examples:

  - <http://autoplot.org/autoplot.jnlp?max-heap-size=2G>
  - <http://autoplot.org/autoplot.jnlp?max-heap-size=2G&version=devel&open=>

## PngWalkTool

The options for `main-class=org.autoplot.pngwalk.PngWalkTool1` are

`template=[URI]&nbsp;start&nbsp;with&nbsp;this&nbsp;URI&nbsp;template&nbsp;(must&nbsp;be&nbsp;the&nbsp;last&nbsp;argument&nbsp;in&nbsp;the&nbsp;link)`  
`nativeLAF=[true|false]&nbsp;use&nbsp;the&nbsp;system&nbsp;look&nbsp;and&nbsp;feel&nbsp;(default:&nbsp;true)`  
`mode=[grid|filmStrip|covers|contextFlow]&nbsp;initial&nbsp;display&nbsp;mode`  
`goto=[2010-01-01]&nbsp;start&nbsp;display&nbsp;at&nbsp;the&nbsp;beginning&nbsp;of&nbsp;this&nbsp;range`  
`qualityControl=[true|false]&nbsp;enable&nbsp;quality&nbsp;control&nbsp;review&nbsp;mode&nbsp;(default:&nbsp;true)`

Example link (note that the `template` argument is last):

<http://autoplot.org/autoplot.jnlp?main-class=org.autoplot.pngwalk.PngWalkTool1&nativeLAF=true&qualityControl=true&mode=grid&goto=2010-01-01&template=http://autoplot.org/data/pngwalk/product_$Y$m$d.png>

or from the command line

`wget&nbsp;-q&nbsp;-O&nbsp;auto.jnlp&nbsp;'`&lt;http://autoplot.org/autoplot.jnlp?main-class=org.autoplot.pngwalk.PngWalkTool1&amp;nativeLAF=true&amp;qualityControl=true&amp;mode=grid&amp;goto=2010-01-01&amp;template=http://autoplot.org/data/pngwalk/product_$Y$m$d.png&gt;`'`  
`javaws&nbsp;auto.jnlp`

## AutoplotUI

The options for `main-class=org.virbo.autoplot.AutoplotUI` are

`bookmarks=[URL]&nbsp;bookmark&nbsp;URL&nbsp;to&nbsp;load&nbsp;`  
`open=[URI]&nbsp;open&nbsp;this&nbsp;URI&nbsp;(must&nbsp;be&nbsp;the&nbsp;last&nbsp;argument&nbsp;in&nbsp;the&nbsp;link)`  
`logConsole=[true|false]&nbsp;enable&nbsp;log&nbsp;console&nbsp;(default:&nbsp;false)`  
`scriptPanel=[true|false]&nbsp;enable&nbsp;script&nbsp;panel&nbsp;(default:&nbsp;false)`  
`script=[URI]&nbsp;run&nbsp;this&nbsp;script&nbsp;after&nbsp;starting.&nbsp;&nbsp;Arguments&nbsp;following&nbsp;are&nbsp;passed&nbsp;into&nbsp;the&nbsp;script&nbsp;as&nbsp;sys.argv`  
`nativeLAF=[true|false]&nbsp;use&nbsp;the&nbsp;system&nbsp;look&nbsp;and&nbsp;feel`  
`print=[URI]&nbsp;print&nbsp;this&nbsp;URI`  
`port=[NUM]&nbsp;enable&nbsp;scripting&nbsp;via&nbsp;this&nbsp;port`

Example (note that the `open` argument is last):

`wget&nbsp;-O&nbsp;auto.jnlp&nbsp;'`&lt;http://autoplot.org/autoplot.jnlp?scriptPanel=false&amp;logConsole=false&amp;open=http://autoplot.org/data/autoplot.cdf&gt;`'`  
`javaws&nbsp;auto.jnlp`

