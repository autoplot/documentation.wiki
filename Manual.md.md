1.  Manual

<!-- end list -->

1.  1.  From autoplot.org

Jump to: \[navigation\](\#column-one), \[search\](\#searchInput)

Audience: Science Community

Purpose: Autoplot is described in this introductory guide. This includes
an initial section on plotting data in Autoplot, and then later sections
introduce scripting and introducing new data sources into Autoplot.

<table>

<colgroup>

<col width="100%" />

</colgroup>

<tbody>

<tr class="odd">

<td>

<div id="toctitle">

<h2 id="contents">

Contents

</h2>

</div>

1.  <a href="#Introduction"><span class="toctext">Introduction</span></a>
    1.  <a href="#Data_is_Identified_with_URIs"><span class="toctext">Data
        is Identified with URIs</span></a>
    2.  <a href="#Browsing_the_Data"><span class="toctext">Browsing the
        Data</span></a>
        1.  <a href="#More_Mouse_Actions"><span class="toctext">More
            Mouse Actions</span></a>
    3.  <a href="#.vap_files"><span class="toctext">.vap
        files</span></a>
    4.  <a href="#Bookmarks"><span class="toctext">Bookmarks</span></a>
    5.  <a href="#File_Cache"><span class="toctext">File
        Cache</span></a>
    6.  <a href="#layout_tab"><span class="toctext">layout
        tab</span></a>
    7.  <a href="#metadata_tab"><span class="toctext">metadata
        tab</span></a>
    8.  <a href="#Autoplot_Plots_Data_From_Many_Sources"><span class="toctext">Autoplot
        Plots Data From Many Sources</span></a>
        1.  <a href="#Overriding_the_Data_Source_Type"><span class="toctext">Overriding
            the Data Source Type</span></a>
    9.  <a href="#Launching_Autoplot"><span class="toctext">Launching
        Autoplot</span></a>
2.  <a href="#Power_Users_and_Admins"><span class="toctext">Power Users
    and Admins</span></a>
    1.  <a href="#Aggregation"><span class="toctext">Aggregation</span></a>
    2.  <a href="#Data_can_be_output_in_many_ways"><span class="toctext">Data
        can be output in many ways</span></a>
    3.  <a href="#There_are_many_hidden_features"><span class="toctext">There
        are many hidden features</span></a>
    4.  <a href="#Das2_Graphics_Library"><span class="toctext">Das2
        Graphics Library</span></a>
    5.  <a href="#Autoplot_DOM"><span class="toctext">Autoplot
        DOM</span></a>
    6.  <a href="#Java_BeansBinding"><span class="toctext">Java
        BeansBinding</span></a>
    7.  <a href="#Autoplot_Data_Handling"><span class="toctext">Autoplot
        Data Handling</span></a>
    8.  <a href="#Scripting"><span class="toctext">Scripting</span></a>
    9.  <a href="#Architecture"><span class="toctext">Architecture</span></a>

</td>

</tr>

</tbody>

</table>

1.  1\\. Introduction

\[\!\[\](/wiki/images/thumb/browserMetaphor.png/180px-browserMetaphor.png)\](/Image:browserMetaphor.png
"browserMetaphor.png")

\[\!\[\](/wiki/skins/common/images/magnify-clip.png)\](/Image:browserMetaphor.png
"Enlarge")

1.  1.  1.1. Data is Identified with URIs

Autoplot ([1](http://www.autoplot.org)(http://www.autoplot.org
"<http://www.autoplot.org>")) plots data from many different sources
using an interface that is familiar and simple.

Data address, or URI, is entered in an address bar, and the data is
plotted with reasonable initial settings.

Data URIs are often URLs, such as the location of an CDF file, plus
additional parameters that identify a plottable parameter. For ASCII
tables, the file resource is identified, and the URI parameters may
configure the parser used to read the data. Here are some example URIs:

\`\`\`

<http://cdaweb.gsfc.nasa.gov/istp_public/data/ace/swe/2008/ac_k0_swe_20080816_v01.cdf?Np>  
<ftp://nssdcftp.gsfc.nasa.gov/spacecraft_data/omni/omni2_1977.dat?time=field0&timeFormat=$Y+$j+$H&column=field8&fill=999.9>

\`\`\`

\[\!\[\](/wiki/images/thumb/Metadata.png/180px-Metadata.png)\](/Image:Metadata.png
"Metadata.png")

\[\!\[\](/wiki/skins/common/images/magnify-clip.png)\](/Image:Metadata.png
"Enlarge")

Metadata is displayed in a tree widget, and is used to discover axis
labels and ranges when the metadata model is known.

Browse to a file resource using file system completions to list the
remote folder. Clicking on the folder icon triggers completion, which is
a list of options that build the URI. Autoplot is able to browse HTTP
and FTP filesystems as if they were local.

\[\!\[\](/wiki/images/thumb/dataSourceCompletions.png/180px-dataSourceCompletions.png)\](/Image:dataSourceCompletions.png
"dataSourceCompletions.png")

\[\!\[\](/wiki/skins/common/images/magnify-clip.png)\](/Image:dataSourceCompletions.png
"Enlarge")

Data Sources provide completion engines to configure the URI. Completion
on the (NASA/SPDF) CDF data source shows plottable parameters.
Completion is triggered by tapping control and space in the address bar.
When the URI is incomplete, for example if just the name of a CDF file
is entered without the parameter name, completion is triggered to guide
the user.

\[\!\[\](/wiki/images/thumb/dataSourceEditorPanel.png/180px-dataSourceEditorPanel.png)\](/Image:dataSourceEditorPanel.png
"dataSourceEditorPanel.png")

\[\!\[\](/wiki/skins/common/images/magnify-clip.png)\](/Image:dataSourceEditorPanel.png
"Enlarge")

Some data sources have graphical user interfaces for creating URIs. For
example, clicking the folder icon for an ASCII text file displays the
data in a table, indicating how the data will be parsed. GUI components
allow the parsing to be configured. When the file is parsed properly,
the ascii file URI is updated and the file is parsed completely for
plotting.

1.  1.  1.2. Browsing the Data

Browsing the data is fast and intuitive.

  -   - zooming\*\*. To zoom in, drag out a range with the left mouse
        button.

The mouse wheel works as in Google maps: press the mouse wheel and drag
to pan the axis. Spin the mouse wheel to zoom in and out. Similar
gestures on the x or y axis will adjust just the one axis.

  -   - undo/redo\*\*. Control-Z will undo the last operation performed,
        and

control-Y will redo the operation. These actions are found under the
"Edit" menu of the menu bar, as well as the option to undo many
operations at once.

  -   - scanning\*\*. At the ends of the x-axis are hidden "scan
        previous" and

"scan next" buttons. These are useful for scanning through a long time
series dataset. Note when control is pressed while the mouse wheel is
spun, the axis will pan instead of zooming.

Right-click on an axis to adjust its properties.

Right-click on a plot, and select "context overview." This creates a
copy of the plot with the same data at the original zoom level. A
"connector" indicates the position of the top plot on the overview plot.

1.  1.  1.2.1. More Mouse Actions

Additional "mouse module" actions are available by right-clicking on the
plot. For example, you can draw a box around points to display data in a
popup with "Display Data," measure the distance between two points with
"Length," or read the mouse position with "Crosshair Digitizer." These
mouse actions are extensible, and scripts may add additional
functionality for interacting with data.

1.  1.  1.3. .vap files

/what is a .vap file /

1.  1.  1.4. Bookmarks

/Section on bookmarking datasets and .vap files/

1.  1.  1.5. File Cache

/how das2 filesystems download data and file cache manager /

1.  1.  1.6. layout tab

/layout tab use/

1.  1.  1.7. metadata tab

/explain the nodes of the tree/

1.  1.  1.8. Autoplot Plots Data From Many Sources

Autoplot plug-ins allow it to access many different forms of data.
Plug-ins adapt file formats, and also interfaces like OpenDAP. For
example, the Java NetCDF code is adapted for Autoplot so that NetCDF
files can be read in. Here are a few examples with the file extensions:

`&nbsp;-&nbsp;Ascii&nbsp;tables&nbsp;(.dat,&nbsp;.txt,&nbsp;.csv)&nbsp;Data&nbsp;in&nbsp;flat&nbsp;ascii&nbsp;tables.&nbsp;By`  
`&nbsp;&nbsp;&nbsp;default&nbsp;a&nbsp;delimiter&nbsp;is&nbsp;identified&nbsp;and&nbsp;newlines&nbsp;separate&nbsp;the&nbsp;fields.`  
`&nbsp;-&nbsp;Binary&nbsp;tables&nbsp;(.bin)&nbsp;Data&nbsp;in&nbsp;flat&nbsp;binary&nbsp;tables.&nbsp;Parameters`  
`&nbsp;&nbsp;&nbsp;configure&nbsp;record&nbsp;length,&nbsp;data&nbsp;types,&nbsp;endianess,&nbsp;etc.`  
`&nbsp;-&nbsp;Excel&nbsp;speadsheets&nbsp;(.xls)&nbsp;Data&nbsp;is&nbsp;read&nbsp;via&nbsp;the&nbsp;Apache&nbsp;POI&nbsp;library.`  
`&nbsp;-&nbsp;CDF&nbsp;files.&nbsp;(.cdf)&nbsp;SPDF&nbsp;CDF&nbsp;files&nbsp;are&nbsp;binary&nbsp;files&nbsp;with&nbsp;embedded`  
`&nbsp;&nbsp;&nbsp;metadata&nbsp;used&nbsp;commonly&nbsp;in&nbsp;Space&nbsp;Physics.`  
`&nbsp;-&nbsp;CEF&nbsp;files.&nbsp;(.cef)&nbsp;Cluster&nbsp;Exchange&nbsp;Format&nbsp;is&nbsp;used&nbsp;on&nbsp;the&nbsp;Cluster`  
`&nbsp;&nbsp;&nbsp;mission.`  
`&nbsp;-&nbsp;NetCDF&nbsp;files.&nbsp;(.nc,&nbsp;.ncml)&nbsp;Binary&nbsp;files&nbsp;with&nbsp;metadata&nbsp;used&nbsp;commonly`  
`&nbsp;&nbsp;&nbsp;in&nbsp;Atmospheric&nbsp;and&nbsp;Oceanic&nbsp;Physics.`  
`&nbsp;-&nbsp;OpenDAP&nbsp;(.dds)&nbsp;HTTP-based&nbsp;servers&nbsp;for&nbsp;transmitting&nbsp;data&nbsp;and&nbsp;metadata`  
`&nbsp;&nbsp;&nbsp;used&nbsp;commonly&nbsp;in&nbsp;Atmospheric&nbsp;and&nbsp;Oceanic&nbsp;Physics,&nbsp;but&nbsp;NASA/SPDF`  
`&nbsp;&nbsp;&nbsp;provides&nbsp;a&nbsp;server&nbsp;as&nbsp;well.`  
`&nbsp;-&nbsp;Fits&nbsp;files.&nbsp;Images&nbsp;used&nbsp;commonly&nbsp;in&nbsp;Astronomy.`  
`&nbsp;-&nbsp;Wav&nbsp;files.&nbsp;(.wav)&nbsp;Sound&nbsp;files&nbsp;are&nbsp;read&nbsp;in,&nbsp;mostly&nbsp;because&nbsp;the&nbsp;files`  
`&nbsp;&nbsp;&nbsp;are&nbsp;familiar&nbsp;and&nbsp;contain&nbsp;both&nbsp;data&nbsp;and&nbsp;metadata.`  
`&nbsp;-&nbsp;Image&nbsp;files.&nbsp;(.png,&nbsp;.jpg)&nbsp;Images&nbsp;are&nbsp;read&nbsp;in,&nbsp;again&nbsp;because&nbsp;the`  
`&nbsp;&nbsp;&nbsp;files&nbsp;are&nbsp;familiar.&nbsp;But&nbsp;occasionally&nbsp;it's&nbsp;useful&nbsp;for&nbsp;digitizing`  
`&nbsp;&nbsp;&nbsp;applications.`  
`&nbsp;-&nbsp;TSDS&nbsp;Server.&nbsp;(.tsds)&nbsp;Virbo&nbsp;Time&nbsp;Series&nbsp;data&nbsp;server&nbsp;has&nbsp;a&nbsp;custom`  
`&nbsp;&nbsp;&nbsp;plug-in&nbsp;for&nbsp;getting&nbsp;data&nbsp;at&nbsp;many&nbsp;time&nbsp;scales.`  
`&nbsp;-&nbsp;QStreams&nbsp;(.qds)&nbsp;is&nbsp;a&nbsp;serialized&nbsp;version&nbsp;of&nbsp;the&nbsp;Autoplot&nbsp;internal`  
`&nbsp;&nbsp;&nbsp;data&nbsp;model,&nbsp;useful&nbsp;for&nbsp;exchanging&nbsp;data,&nbsp;caching,&nbsp;etc.`

To see a list of the active plug-ins, enter "<about:plugins>" in the
address bar.

1.  1.  1.8.1. Overriding the Data Source Type

Often you need to explicitly set the data source type, for example, with
a binary file with a .dat extension. In this case you can fully-qualify
the URI with the extension:

\`\`\`

`vap+bin:file:///home/user/data/foo.dat`

\`\`\`

1.  1.  1.9. Launching Autoplot

The production version of Autoplot is launched from a link at the top of
[2](http://www.autoplot.org)(http://www.autoplot.org
"<http://www.autoplot.org>").

Autoplot is released using Sun Microsystems' Java Webstart and runs on
Java 1.5. When webstart is properly configured, Autoplot is launched by
clicking a link on a web site. Most desktops have Java installed already
and can run webstart applications. The production version of Autoplot is
linked at the top of www.autoplot.org.

Java can be downloaded freely from Sun (or Apple), and instructions for
configuring webstart can be found at www.autoplot.org.

Development versions of Autoplot are distributed on the Autoplot site.
These releases help to prove new features and provide quick access to
bugfixes without the rigor of a production-quality release.

Note that Autoplot is also supported as a single executable jar file, an
applet, and as a servlet.

1.  2\\. Power Users and Admins

Autoplot is different from other plotting tools in a number of ways:

`&nbsp;-&nbsp;simple,&nbsp;general-purpose&nbsp;interface&nbsp;increases&nbsp;acceptance&nbsp;and&nbsp;broadens`  
`&nbsp;&nbsp;&nbsp;utility`  
`&nbsp;-&nbsp;Java&nbsp;Webstart&nbsp;makes&nbsp;installation&nbsp;and&nbsp;maintenence&nbsp;trivial`  
`&nbsp;-&nbsp;remote&nbsp;filesystem&nbsp;layer&nbsp;plus&nbsp;aggregation&nbsp;templates&nbsp;provide&nbsp;excellent`  
`&nbsp;&nbsp;&nbsp;browsing&nbsp;using&nbsp;a&nbsp;simple&nbsp;server`  
`&nbsp;-&nbsp;handles&nbsp;data&nbsp;at&nbsp;many&nbsp;levels&nbsp;of&nbsp;abstraction,&nbsp;from&nbsp;array&nbsp;of&nbsp;numbers&nbsp;to`  
`&nbsp;&nbsp;&nbsp;timeseries&nbsp;with&nbsp;physical&nbsp;units`  
`&nbsp;-&nbsp;all&nbsp;data&nbsp;is&nbsp;converted&nbsp;to&nbsp;standard,&nbsp;uniform&nbsp;model`  
`&nbsp;-&nbsp;anti-aliased&nbsp;fonts&nbsp;and&nbsp;graphics&nbsp;improves&nbsp;ledgibility&nbsp;and&nbsp;appearance`  
`&nbsp;-&nbsp;highly&nbsp;interactive&nbsp;graphics&nbsp;components`  
`&nbsp;-&nbsp;extensible&nbsp;plug-in&nbsp;data&nbsp;sources`  
`&nbsp;-&nbsp;plug-ins&nbsp;output&nbsp;digital&nbsp;data&nbsp;to&nbsp;Excel,&nbsp;CDF,&nbsp;many&nbsp;others&nbsp;to&nbsp;come`  
`&nbsp;-&nbsp;Jython&nbsp;scripting&nbsp;allows&nbsp;derivation&nbsp;of&nbsp;new&nbsp;datasets,&nbsp;complex`  
`&nbsp;&nbsp;&nbsp;applications,&nbsp;and&nbsp;programmatic&nbsp;control`  
`&nbsp;-&nbsp;separation&nbsp;of&nbsp;Model&nbsp;and&nbsp;Controller&nbsp;code&nbsp;from&nbsp;View&nbsp;allows&nbsp;for&nbsp;use&nbsp;on`  
`&nbsp;&nbsp;&nbsp;the&nbsp;server-side&nbsp;as&nbsp;well&nbsp;as&nbsp;client-side`  
`&nbsp;-&nbsp;open-source,&nbsp;and&nbsp;building&nbsp;procedure&nbsp;documented&nbsp;from&nbsp;SVN&nbsp;checkout&nbsp;to`  
`&nbsp;&nbsp;&nbsp;invocation`

In this section we explore some of the more advanced features of
Autoplot.

1.  1.  2.1. Aggregation

You can use file name templates to aggregate multiple files into a long
time series. MenuBar-\\\>Bookmarks-\\\>Make Aggregation can do this
automatically.

1.  1.  2.2. Data can be output in many ways

`&nbsp;-&nbsp;Render&nbsp;to&nbsp;SVG,&nbsp;PNG,&nbsp;and&nbsp;PDF`  
`&nbsp;-&nbsp;Save&nbsp;Autoplot&nbsp;configuration&nbsp;to&nbsp;.vap&nbsp;file`  
`&nbsp;-&nbsp;Copy&nbsp;and&nbsp;Paste&nbsp;image&nbsp;into&nbsp;email&nbsp;or&nbsp;PowerPoint`  
`&nbsp;-&nbsp;Export&nbsp;Data&nbsp;to&nbsp;ASCII&nbsp;table,&nbsp;Excel&nbsp;Spreadsheet,&nbsp;CDF,&nbsp;Binary&nbsp;table`

1.  1.  2.3. There are many hidden features

`&nbsp;-&nbsp;The&nbsp;menu&nbsp;bar&nbsp;contains&nbsp;many&nbsp;features,&nbsp;such&nbsp;as&nbsp;exporting&nbsp;data,`  
`&nbsp;&nbsp;&nbsp;bookmarks,&nbsp;and&nbsp;local&nbsp;file&nbsp;cache&nbsp;management.`  
`&nbsp;-&nbsp;The&nbsp;Tabs&nbsp;&quot;Canvas,&quot;&nbsp;&quot;Axis,&quot;&nbsp;&quot;Metadata,&quot;&nbsp;etc,&nbsp;undock&nbsp;so&nbsp;that&nbsp;the`  
`&nbsp;&nbsp;&nbsp;panels&nbsp;can&nbsp;be&nbsp;viewed&nbsp;side-by-side.`

1.  1.  2.4. Das2 Graphics Library

Das2 is the graphics library used for rendering and interacting with the
plots. The library provides many of the useful features found in
Autoplot, such as:

`&nbsp;-&nbsp;Anti-aliased&nbsp;graphics&nbsp;rendered&nbsp;with&nbsp;the&nbsp;Java&nbsp;2D&nbsp;library.`  
`&nbsp;-&nbsp;Rendering&nbsp;directly&nbsp;to&nbsp;SVG,&nbsp;PDF,&nbsp;and&nbsp;PNG.`  
`&nbsp;-&nbsp;Mouse&nbsp;Modules.&nbsp;Mouse&nbsp;Modules&nbsp;handle&nbsp;the&nbsp;low-level&nbsp;mouse&nbsp;events&nbsp;to`  
`&nbsp;&nbsp;&nbsp;create&nbsp;useful&nbsp;science&nbsp;actions&nbsp;such&nbsp;as&nbsp;horizontal,&nbsp;vertical,&nbsp;and`  
`&nbsp;&nbsp;&nbsp;angle&nbsp;data&nbsp;slicing.&nbsp;Many&nbsp;modules&nbsp;such&nbsp;as&nbsp;length,&nbsp;display&nbsp;selected`  
`&nbsp;&nbsp;&nbsp;data,&nbsp;and&nbsp;crosshair&nbsp;digitizer&nbsp;are&nbsp;selected&nbsp;by&nbsp;right-clicking&nbsp;on&nbsp;the`  
`&nbsp;&nbsp;&nbsp;component.`  
`&nbsp;-&nbsp;Property&nbsp;Editors.&nbsp;Many&nbsp;graph&nbsp;components&nbsp;and&nbsp;the&nbsp;DOM&nbsp;can&nbsp;be&nbsp;edited&nbsp;by`  
`&nbsp;&nbsp;&nbsp;right-click,&nbsp;edit&nbsp;properties.&nbsp;This&nbsp;component&nbsp;edits&nbsp;any&nbsp;Java&nbsp;Bean,`  
`&nbsp;&nbsp;&nbsp;quering&nbsp;the&nbsp;object&nbsp;for&nbsp;its&nbsp;adjustable&nbsp;properties.&nbsp;Also&nbsp;this&nbsp;can&nbsp;edit`  
`&nbsp;&nbsp;&nbsp;multiple&nbsp;nodes&nbsp;of&nbsp;the&nbsp;same&nbsp;type&nbsp;simultaneously.&nbsp;For&nbsp;example,&nbsp;select`  
`&nbsp;&nbsp;&nbsp;a&nbsp;few&nbsp;panels,&nbsp;then&nbsp;edit&nbsp;panels.`  
`&nbsp;-&nbsp;Tear&nbsp;Off&nbsp;Tabs.&nbsp;The&nbsp;application&nbsp;comes&nbsp;up&nbsp;as&nbsp;a&nbsp;deck&nbsp;of&nbsp;tabs&nbsp;containing`  
`&nbsp;&nbsp;&nbsp;different&nbsp;component&nbsp;groups:&nbsp;plot,&nbsp;style,&nbsp;axes,&nbsp;etc.&nbsp;Any&nbsp;of&nbsp;these&nbsp;can`  
`&nbsp;&nbsp;&nbsp;be&nbsp;undocked&nbsp;into&nbsp;a&nbsp;separate&nbsp;pane&nbsp;for&nbsp;side-by-side&nbsp;viewing.&nbsp;Also&nbsp;the`  
`&nbsp;&nbsp;&nbsp;&quot;slide&nbsp;right&quot;&nbsp;feature&nbsp;has&nbsp;been&nbsp;added&nbsp;recently,&nbsp;which&nbsp;creates&nbsp;a&nbsp;new`  
`&nbsp;&nbsp;&nbsp;window&nbsp;that&nbsp;is&nbsp;stuck&nbsp;to&nbsp;the&nbsp;original&nbsp;pane.`  
`&nbsp;-&nbsp;Renderers.&nbsp;The&nbsp;data&nbsp;is&nbsp;rendered&nbsp;with&nbsp;das2&nbsp;renderer&nbsp;objects.&nbsp;Editing`  
`&nbsp;&nbsp;&nbsp;the&nbsp;renderer&nbsp;directly&nbsp;allows&nbsp;fine&nbsp;control&nbsp;of&nbsp;rendering.`

More information about it is available at
[3](http://www.das2.org)(http://www.das2.org "<http://www.das2.org>").

1.  1.  2.5. Autoplot DOM

The DOM is a tree of objects that represent the application state. This
tree is used to create configuration files (.vap files), store
information for undo/redo, and describe the unlimited number of
configurations for the application. For example, application.plots is
the array of all the plots on the canvas. application.panels are the
panels that render the data URIs onto the plots. You can look at the DOM
(and edit any property of the application) with Edit-\\\>Edit DOM on the
menu bar.

Note many of the nodes of the DOM tree have a "controller" node below
them. The controller object manages the node, and properties under it
will not part of the application state and will not be saved to .vap
files. Note that by way of the controller, you can drill down into the
das2 objects that are used to implement the application.

1.  1.  2.6. Java BeansBinding

Java BeansBinding is a relatively new java technology. It makes it easy
to connect properties of objects together, and is used throughout
Autoplot to make a flexible application. For example, you can add a
binding that forces the y-axes of all the plots to have the same range.
This is done graphically by right-clicking on a y-axis, select "Add
Binding..." then "Bind to Plot Above". As new plots are plotted,
Autoplot may guess if the plot should be automatically added to the
application's timeRange property so all time axes display the same time.
Bindings can be created programmatically from the console with the
"bind" command.

1.  1.  2.7. Autoplot Data Handling

Autoplot uses Data Source Plug-ins to access new data sources. The
plug-ins standardize the data and metadata, but also provide the schema
for creating valid URIs. Data sources are registered by extension and
optionally mime-type. A URI can explicitly request a data source by
using "vap+ext:" as the uri scheme. Some plug-ins also provide
formatting, adding another option to the export data dialog. You can
look at the list of loaded plug-ins by entering "<about:plugins>" in the
address bar.

"QDataset" is the working name for the internal data model. It borrows
good ideas from NetCDF, CDF, and CEF. It uses a thin syntax layer and
semmantics to achieve abstraction. QDataSets can be serialized to a
"QStream" without any information loss.

1.  1.  2.8. Scripting

Jython is the Python language in Java. Autoplot presents a programming
interface so that Jython can be used to programmatically control
Autoplot. QDataSets can be used with operator overloading to form an
expressive language with rich operators, such as unit-aware addition,
slicing and subsetting.

New datasets can be derived using Jython scripts. There are example
scripts on the Autoplot website.

Note, Autoplot can also provide data to IDL and Matlab. This is
documented on the Autoplot website.

Jython scripting introduces flexibility. For example, two parameters are
read in and plotted against one another. Scripting is also used for
batch plotting of data, adding features, and other tasks.

The Script panel is enabled using Options-\\\>Enable Feature-\\\>Script
Panel.

1.  1.  2.9. Architecture

Model-View-Controller Architecture makes Autoplot well-suited for server
side applications as well. An example servlet is provided that shows how
Autoplot and Tomcat make a high-performance graphics server.

Retrieved from "\<<http://autoplot.org//Manual>\>"

1.  1.  Views

`&nbsp;-&nbsp;[Article](/Manual&nbsp;&quot;View&nbsp;the&nbsp;content&nbsp;page&nbsp;[c]&quot;)`

`&nbsp;-&nbsp;[Discussion](/Talk:Manual&nbsp;&quot;Discussion&nbsp;about&nbsp;the&nbsp;content&nbsp;page&nbsp;[t]&quot;)`

`&nbsp;-&nbsp;[View`  
`&nbsp;&nbsp;&nbsp;source](/wiki/index.php?title=Manual&amp;action=edit&nbsp;&quot;This&nbsp;page&nbsp;is&nbsp;protected.&nbsp;You&nbsp;can&nbsp;view&nbsp;its&nbsp;source.&nbsp;[e]&quot;)`

`&nbsp;-&nbsp;[History](/wiki/index.php?title=Manual&amp;action=history&nbsp;&quot;Past&nbsp;versions&nbsp;of&nbsp;this&nbsp;page.&nbsp;[h]&quot;)`

1.  1.  Personal tools

`&nbsp;-&nbsp;[Log&nbsp;in&nbsp;/&nbsp;create`  
`&nbsp;&nbsp;&nbsp;account](/wiki/index.php?title=Special:Userlogin&amp;returnto=Manual&nbsp;&quot;You&nbsp;are&nbsp;encouraged&nbsp;to&nbsp;log&nbsp;in,&nbsp;it&nbsp;is&nbsp;not&nbsp;mandatory&nbsp;however.&nbsp;[o]&quot;)`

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
`&nbsp;&nbsp;&nbsp;here](/Special:Whatlinkshere/Manual&nbsp;&quot;List&nbsp;of&nbsp;all&nbsp;wiki&nbsp;pages&nbsp;that&nbsp;link&nbsp;here&nbsp;[j]&quot;)`

`&nbsp;-&nbsp;[Related`  
`&nbsp;&nbsp;&nbsp;changes](/Special:Recentchangeslinked/Manual&nbsp;&quot;Recent&nbsp;changes&nbsp;in&nbsp;pages&nbsp;linked&nbsp;from&nbsp;this&nbsp;page&nbsp;[k]&quot;)`

`&nbsp;-&nbsp;[Upload&nbsp;file](/Special:Upload&nbsp;&quot;Upload&nbsp;images&nbsp;or&nbsp;media&nbsp;files&nbsp;[u]&quot;)`

`&nbsp;-&nbsp;[Special`  
`&nbsp;&nbsp;&nbsp;pages](/Special:Specialpages&nbsp;&quot;List&nbsp;of&nbsp;all&nbsp;special&nbsp;pages&nbsp;[q]&quot;)`

`&nbsp;-&nbsp;[Printable`  
`&nbsp;&nbsp;&nbsp;version](/wiki/index.php?title=Manual&amp;printable=yes&nbsp;&quot;Printable&nbsp;version&nbsp;of&nbsp;this&nbsp;page&nbsp;[p]&quot;)`

`&nbsp;-&nbsp;[Permanent`  
`&nbsp;&nbsp;&nbsp;link](/wiki/index.php?title=Manual&amp;oldid=6491&nbsp;&quot;Permanent&nbsp;link&nbsp;to&nbsp;this&nbsp;version&nbsp;of&nbsp;the&nbsp;page&quot;)`

\[\!\[Powered by
MediaWiki\](/wiki/skins/common/images/poweredby\_mediawiki\_88x31.png)\](http://www.mediawiki.org/)

`&nbsp;-&nbsp;This&nbsp;page&nbsp;was&nbsp;last&nbsp;modified&nbsp;12:41,&nbsp;27&nbsp;January&nbsp;2017.`

`&nbsp;-&nbsp;This&nbsp;page&nbsp;has&nbsp;been&nbsp;accessed&nbsp;3,596&nbsp;times.`

`&nbsp;-&nbsp;[Privacy`  
`&nbsp;&nbsp;&nbsp;policy](/autoplot.org:Privacy_policy&nbsp;&quot;autoplot.org:Privacy&nbsp;policy&quot;)`

`&nbsp;-&nbsp;[About`  
`&nbsp;&nbsp;&nbsp;autoplot.org](/autoplot.org:About&nbsp;&quot;autoplot.org:About&quot;)`

`&nbsp;-&nbsp;[Disclaimers](/autoplot.org:General_disclaimer&nbsp;&quot;autoplot.org:General&nbsp;disclaimer&quot;)`

