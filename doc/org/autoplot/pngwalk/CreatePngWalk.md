# org.autoplot.pngwalk.CreatePngWalkCreatePngWalk makes a sequence of images from a .vap file or the current state.
 This is used with PngWalkTool to quickly flip through the images once they
 are created.  This was once a Python script, but it got complex enough that it was useful to
 rewrite it in Java.
CreatePngWalk( )


***
<a name="doBatch"></a>
# doBatch
doBatch( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> times, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> readOnlyDom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/CreatePngWalk/Params.html">org.autoplot.pngwalk.CreatePngWalk.Params</a> params, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

run the pngwalk for the list of times.  The dom argument is copied so the
 scientist can continue working while the pngwalk is run.

### Parameters:
times - list of times to run.  If a time contains a ": ", then the first part is the label and after is the exact time.
<br>readOnlyDom - the dom to render for each time.
<br>params - outputFolder and spec.
<br>mon - progress monitor to provide feedback about the run.

### Returns:
0 if any were successful, 10 otherwise.

<a href="https://github.com/autoplot/dev/search?q=doBatch&unscoped_q=doBatch">[search for examples]</a>

doBatch( <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Iterator.html">java.util.Iterator</a> times, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> size, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> readOnlyDom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/CreatePngWalk/Params.html">org.autoplot.pngwalk.CreatePngWalk.Params</a> params, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a><br>
***
<a name="doIt"></a>
# doIt
doIt( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Application.html">org.autoplot.dom.Application</a> dom, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/CreatePngWalk/Params.html">org.autoplot.pngwalk.CreatePngWalk.Params</a> params ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>

run the pngwalk. If the params are null, then prompt the user with a GUI.
 The pngwalk is run by resetting the timeRange field of the vap to each step
 of the sequence.

### Parameters:
dom - the state from which a pngwalk is to be produced.
<br>params - a parameters structure (e.g. batch processing) or null.

### Returns:
an integer exit code where 0=success, 10=bad time format, 11=caught exception, 12=uncaught exception

<a href="https://github.com/autoplot/dev/search?q=doIt&unscoped_q=doIt">[search for examples]</a>

***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

command-line support for creating PNGWalks.  When PNGWalks are created 
 interactively in Autoplot, this is used as well.

### Parameters:
args - see the code for the argument list.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="writeHTMLFile"></a>
# writeHTMLFile
writeHTMLFile( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/pngwalk/CreatePngWalk/Params.html">org.autoplot.pngwalk.CreatePngWalk.Params</a> params, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/ArrayList.html">java.util.ArrayList</a> pngFilenameArrayThumbs, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/ArrayList.html">java.util.ArrayList</a> pngFilenameArrayBig, <a href="https://docs.oracle.com/javase/9/docs/api/java/util/ArrayList.html">java.util.ArrayList</a> timeLabels ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Method to write HTML file of all the pictures to give a gallery view

### Parameters:
params - a CreatePngWalk.Params
<br>pngFilenameArrayThumbs - a java.util.ArrayList
<br>pngFilenameArrayBig - a java.util.ArrayList
<br>timeLabels - a java.util.ArrayList

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=writeHTMLFile&unscoped_q=writeHTMLFile">[search for examples]</a>

