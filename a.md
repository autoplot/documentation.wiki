# Glossary

## CDAWeb Data Source 
<a name='CDAWeb'></a>
The CDAWeb is a center at NASA/Goddard which stores data from Earth-orbiting missions.

<a name="Data_Representation"></a><h2> <span class="mw-headline">1.1.  Data Representation </span></h2>

<b>dataset</b> Structured set of numbers having scientific meaning.  This contains both dependent and independent parameters, such an array Density values which are a function of Time: Density[Time]

<b>metadata</b> Data describing the data. For example, the data are numbers representing Density which is a function of Time; and but metadata might include the labels "Density" and "Time" and which spacecraft collected it.  Metadata is often split into "use" and "discovery" metadata, where use would be things you need to know to use the data, such as the units and axis labels; while discovery is what was used to find the data, such as the spacecraft and instrument name.

<b>QDataSet</b> Autoplot's method for representing a dataset, or data model.  It allows representing trivial data such as the scalar "6.2", Density tabulated as a function of time, spectrograms, or complex joins of tables.  See <a href="/QDataSet" title="QDataSet">QDataSet</a>.

<b>rank</b> the number of indices of a QDataSet.  E.g. Density[Time] is a rank 1 dataset with the one index corresponding to time; Flux[Time,Energy] is a rank 2 dataset.

<b>dataset geometry</b> the structure of the dataset, including its rank and dimension lengths.

<b>join dataset</b> like an array of datasets, where each of the elements has a dataset with like properties.  For example, an instrument that has several sampling modes would produce this sort of data.  See ragged dataset.

<b>simple bundle dataset</b> rank N dataset containing a number of rank N-1 datasets.  For example, ds= bundle( time, density, temperature ) where time, density and temperature results in a rank 2 bundle dataset, with ds[m,3] elements.

<b>qube</b> Constraint to arrays that each element is the same thing, e.g. a 4x5 Array is 4 5-element arrays.  This is opposed to Java arrays which are the more general array of arrays, where each array can have different length ("ragged arrays" or "city skyline").  In QDataSet, this extends to the metadata, where each element has the same type of metadata.  Most formats are constrained to qubes.  For example, any variable in a CDF file is a qube.  The das2server

<b>ragged dataset</b> Opposite of a qube dataset, where each slice of a join may have a different geometry (e.g. 1st is 1144 by 43, 2nd is 1144 by 18, etc.)

<b>interface</b> vs <b>implementation</b>  An interface is how you interact with an object, and the implementation is how the object is coded to provide that interface.

<b>backing</b> or <b>backed</b> The native data store for the dataset.  Since a QDataSet is an interface, clients needn't worry about the mechanics of the data storage in arrays or memory-mapped files.  For example, a 2-index QDataSet may be backed by a single-index double array or by a file that has been memory-mapped into Java.

<b>mutable</b> or <b>writable</b> QDataSets are immutable, meaning that once created they cannot be modified.  However, it is common that functions will return versions of the data that can be modified.  Further complicating things, Jython's datasets are often mutable, and duck typing means that it's easy for users to assume that all datasets are mutable.

<b>buckshot data</b> data with the independent data distributed randomly.  This is opposed to gridded data, where the independent data is taken at somewhat regular intervals.

<b>gridded data</b> data with the independent data distributed regularly, such as in the rows and columns of a spectrogram.

<b>context</b> term used preserve information, as in "out of context."  For example if a spectrogram is sliced at an energy, then the slice location (e.g. 300eV) is the context for the new dataset, and it can be displayed alongside the data so that the data is not presented out of context.  Similarly, the Plot objects have a context property, which allows them to control a context, typically a timerange when comparing two slices of a time series, so no time axis is visible.

<b>timerange</b> an interval of time, formatted and parsed in concise string messages, like "2016-05-05" for May 5, 2016.  See [<a href="http://autoplot.org//help#Time_Parsing_.2F_Formatting" class="external text" title="http://autoplot.org//help#Time_Parsing_.2F_Formatting" rel="nofollow">more about times</a>].  These are a special case of DatumRange, which is an interval in a physical dimension, with a minimum to a maximum.

<a name="Data_Operations"></a><h2> <span class="mw-headline">1.2.  Data Operations </span></h2>

<b>flatten</b> take arbitrary dataset and make in into rank 2 ds[n,m] where n is the total number of points, and m is the number of physical dimensions.

<b>grid</b> take flattened data and attempt to form gridded data in a rank 2,3, or 4 qube.

<b>slice</b> extract the elements of one of the dimensions reducing the rank by 1.  For example slice0(0) takes ds[3,4,5] and returns ds[4,5]

<a name="Data_Formats"></a><h2> <span class="mw-headline">1.3.  Data Formats </span></h2>

<b>CDF</b> Common Data Format developed at NASA

<b>HDF5</b> Hierarchical Data Format is a binary format with abstractions like named multi-dimensional qube arrays of data.

<b>NetCDF</b> Data Format now based on HDF5 that is used in earth sciences.

<b>ASCII Table</b> A text file with records delimited by new lines, and fields within each record delimited by spaces, commas or column position.  Each record must contain the same number of records, and those that do not are considered to be comment lines and are ignored.  The first line can contain field labels and units.

<b>OpenDAP</b> Not really a format but a protocol for communicating data over the web.

<b>Rich ASCII</b> Ascii file with special JSON metadata at the beginning, providing additional metadata and data relationships similar to CDF.

<b>Rich PNG</b> PNGs created by Autoplot (and possibly other systems) that contains axis transformations and labels in a roughly 1 KB of additional size.  This allows users to "grep" for axis labels and use the pngwalk tool to look up coordinates.  <a href="http://autoplot.org/developer.richPng" class="external autonumber" title="http://autoplot.org/developer.richPng" rel="nofollow">[1]</a>



<a name="URIs"></a><h2> <span class="mw-headline">1.4.  URIs </span></h2>

<b>URI</b> Uniform resource identifier, and in Autoplot these specifically refer to data sets.  For example, vap+cdf:<a href="http://autoplot.org/data/autoplot.cdf?BGSEc" class="external free" title="http://autoplot.org/data/autoplot.cdf?BGSEc" rel="nofollow">http://autoplot.org/data/autoplot.cdf?BGSEc</a> refers to data in a NASA CDF file, and vap+inline:linspace(0,5*PI,100)&amp;sin(linspace(0,5*PI,100)) refers to a sine wave.

<b>file</b> is used to represent a local file or anything that could be downloaded and used as a file.  For example, <a href="http://autoplot.org/data/2010_061_17_41_40.txt" class="external free" title="http://autoplot.org/data/2010_061_17_41_40.txt" rel="nofollow">http://autoplot.org/data/2010_061_17_41_40.txt</a> is a file.

<b>folder</b> is a container for files.  For example, <a href="http://autoplot.org/data/" class="external free" title="http://autoplot.org/data/" rel="nofollow">http://autoplot.org/data/</a> is a folder.

<b>filesystem</b> a heirarchy of folders and the files contained within.  Autoplot is able to treat a local folder and http location (<a href="http://autoplot.org/data/" class="external free" title="http://autoplot.org/data/" rel="nofollow">http://autoplot.org/data/</a>) as filesystems.  Supported filesystem types include FTP, HTTP, SFTP, and .zip files.

<b>switch</b> Like an IDL keyword, switch is used to refer to named parameters in URIs and Python function calls.  For example, in "<a href="http://autoplot.org/data/2010_061_17_41_40.txt?column=field8&amp;where=field8.gt(1e-16)" class="external free" title="http://autoplot.org/data/2010_061_17_41_40.txt?column=field8&amp;where=field8.gt(1e-16)" rel="nofollow">http://autoplot.org/data/2010_061_17_41_40.txt?column=field8&amp;where=field8.gt(1e-16)</a>" the switch "where" is used to extract a subset of the data.

<b>vap file</b> an xml file containing an Autoplot canvas configuration, like a .doc file is to Microsoft Word or .html is to Firefox.

<b>events file</b> ASCII file containing three columns: start time, end time, and event label.  These are used to identify orbits, control PNG Walk generation, and mark events. (See events list.)

<a name="Within_the_application"></a><h2> <span class="mw-headline">1.5.  Within the application </span></h2>

<b>DOM</b> Taken from web terminology, it is the configuration of the application.  

<b>canvas</b> the 2-D space on which the application resides.

<b>plot</b> a rectangular areas using two axes to form a 2-D space, and a third colorbar axis controlling data to color.

<b>plotElement</b> controls how data is painted onto a plot using the plot's axes, keeping track of the data, plot, and render type.

<b>property</b> a controllable aspect of a plot, plotElement, or any DOM component.

<b>binding</b> a connection between two properties of the DOM.  For example, each plot typically has its x-axis' range property bound to the application timeRange property, so a stack of plots all show the same time range.

<b>connector</b> component that relates two axes, drawing lines to show where they reside with respect to one another.  For example, the "context overview" shows the top plot as a short, more detailed interval, connected to a longer interval plot below.

<b>renderer</b> is the Das2 component that paints data onto plot.  Examples include "spectrogram" and "eventsBar".  Autoplot picks the renderer appropriate for the data, but the scientist (or script) can override this.  This shows rendering types: <a href="http://autoplot.org/developer.renderTypes" class="external free" title="http://autoplot.org/developer.renderTypes" rel="nofollow">http://autoplot.org/developer.renderTypes</a>

<b>keyword</b> See named parameter.  IDL uses this name for its similar idiom, and keyword is sometimes used as a synonym.

<b>switch</b> See named parameter.  Unix commands uses this name for its similar idiom, and switch was used for a while to describe Jython named parameters.

<b>named parameter</b> a Jython function parameter which is defined by name rather than position, similar to IDL keywords.  For example, in "plot( ds, index=1 )" index is a named parameter, and ds is a positional parameter.

<br/>

<a name="Developer_Notes"></a><h2> <span class="mw-headline">1.6.  Developer Notes </span></h2>

<b>browse trigger</b> code which is triggered by a URI in the DataSetSelector with the "inspect" button pressed.

<b>inspect button</b> folder and magnifier.

<b>play button</b> green triangle pointed west. 

<b>GUI</b> graphical user interface.

<b>data source editor</b> Editor provided for a particular data source, such as CDF files, which edits URIs.

<a name="Institutions"></a><h2> <span class="mw-headline">1.7.  Institutions </span></h2>
These are workgroup and institution references are found in documentation and bug tickets.
<b>LANL</b> Los Alamos National Labs.  Los Alamos, New Mexico, USA

<b>NMC</b> New Mexico Consortium.  Los Alamos, New Mexico, USA

<b>GMU</b> George Mason University.

<b>APL</b> Applied Physics Labs.  Laurel, Maryland, USA

<b>ESA</b> European Space Agency

<b>NASA</b> National Aeronautics and Space Administration.  Greenbelt, MD

<b>U. Iowa</b> The University of Iowa, Iowa City, Iowa, USA

<b>UNH</b> University of New Hampshire.  Durham, New Hampshire

<b>Aerospace</b> The Aerospace Corporation.

<b>UCLA</b> University of California, Los Angeles, California, USA

<b>SWRi</b> Southwest Research Institute.  

<b>CDAWeb</b> The workgroup at NASA/Goddard which created and manages the CDF file specification and data sets.


<a name="Not_Categorized"></a><h2> <span class="mw-headline">1.8.  Not Categorized </span></h2>

<b>TSB</b> Time Series Browse, the capability for a data source to span long time intervals (years) but typically browsing is done by day.  Autoplot uses the TimeSeriesBrowse capability to query for new time ranges.  Datasets can also have a resolution which will load a reduced version of the data, and will always have an intrinsic resolution which is the limit of how fine the resolution can be.

<b>TCA</b> Time Correlated Annotations are das2-specific name for additional information added to x-axis ticks when browsing through time.  This is often called ephemeris data.  See <a href="http://autoplot.org/cookbook#Add_Axis_Annotations" class="external free" title="http://autoplot.org/cookbook#Add_Axis_Annotations" rel="nofollow">http://autoplot.org/cookbook#Add_Axis_Annotations</a> for how these are added.

<b>Axis Annotations</b> ephemeris data attached to the x axis major ticks, in addition to the time values at each tick.

<b>Annotations</b> Text which can be attached to plots, data, and the canvas, for adding titles or pointing out features.

<b>Matlab</b> Data analysis software often used in engineering but often in Space Physics as well.

<b>IDL</b> Data analysis software often used in Space Physics and Medicine.

<b>Jython</b> Python implemented in Java.  This is the Python Autoplot uses.  All Java libraries are available to it, but Python codes such as SciPy are not (<a href="http://jyni.org/" class="external text" title="http://jyni.org/" rel="nofollow">yet</a>).

<b>ISO8601</b> ISO spec for formatting time that everyone should know and we can all agree on, where Year comes first then less significant components follow.  For example, 2014-01-01T00:00Z is a well-formatted time.  The specification also defines time spans, and this is supported somewhat as well.  <a href="http://en.wikipedia.org/wiki/ISO_8601" class="external free" title="http://en.wikipedia.org/wiki/ISO_8601" rel="nofollow">http://en.wikipedia.org/wiki/ISO_8601</a>

<b>JSON</b> Structured ASCII format, often used where XML shouldn't be used.  XML data is all strings with explicit schemes, where JSON is String,Float, and Integer types with duck typing.

<b>gzip</b> Compression format that has the feature that it can be streamed, is freely available, and is supported in most programming environments.

<b>zip file</b> Hierarchical files and folders contained in one file.  

<b>jar file</b> a .zip file used to distribute Java software.

<b>jumbojar</b> a jar file containing all the software needed to run the application, which also contains a unix bash script at the beginning of the file, that will launch the software on Linux.

<b>single jar</b> another name used for jumbojars.

<b>human-readable</b> Expression used often in documentation to indicate the result should only be interpreted by humans and never machines.  For example, toString output should never be parsed, as it can be changed to improve the human interface.

<b>events list</b> list of time intervals of interest.  In Autoplot these ranges are often accompanied with an RGB color and text label.  They are used to control the xaxis to jump around to convenient times, enumerate orbit numbers, and to control pngwalk generation.

<b>orbits list</b> a special case of an events list enumerating the orbits of a spacecraft.  Typically these are contiguous in time, but need not be.

<b>orbits file</b> special case of a csv or text file, where it is three or four columns, having startTime, endTime, [rgbColor,] label.  

<b>orbit time range</b> string encoding a time interval from an orbits file, like "orbit:junoPP:7"

<b>ad-hoc orbit time range</b> orbits time range, with the filename, like "<a href="http://das2.org/Orbits/de1.dat" class="external free" title="http://das2.org/Orbits/de1.dat" rel="nofollow">http://das2.org/Orbits/de1.dat</a>"

<b>data mashing</b> the practice of taking several datasets and combining them to create a new dataset.  For example, take B magnitude and calculate FCE by dividing, or taking a noisy dataset and filter on a quality index.

<b>dashup</b> the working name for the Autoplot utility for doing data mashing.  "Mashup" is the final name.

<b>filters</b> alias for the processes in the process stream.  Autoplot allows users to "pipe" data through a set of processes.

<b>process chain</b> better name for the processes applied to the data before plotting.  Filters have the problem that one filter type might be to filter data more than 1000.

<b>GUI</b> Graphical user interface, the buttons, text areas, and other components that make and control an application.

<b>Data Source</b> A source of data for Autoplot, namely the software that can take a URI and produce a QDataSet, and often provides GUI controls.

<b>Data Source Editor</b> The GUI used to control URIs for a Data Source.

<b>event</b> an interval in time, often with associated label and color.  See <b>events list</b>

<b>event</b> a Java object representing a human action (e.g. button press) or timer expiring.

<b>URI</b> uniform resource identifier, in Autoplot's case identifying a data source and its configation.

<b>Idempotence</b> a function which once applied will always have the same result, like abs or mod, or makeMonotonic.

<a name="Synonyms"></a><h1> <span class="mw-headline">2.  Synonyms </span></h1>
Dataset "size" and "dimensions" are both used to mean the same thing.  "Geometry" refers to the overall structure.  The "size" command returns an array of lengths for each dimension of the qube dataset.  "ELEMENT_DIMENSIONS" returns an array of lengths as well, and should be renamed "ELEMENT_SIZE".
Unfortunately "variables" and "parameters" are used interchangeably.  "variable" should refer to a named quantity in a script, and parameter should refer to an interface.  A script has parameters which controls variables within.  A CDF file has "parameters" but these are also called variables in other contexts.
