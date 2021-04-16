# org.autoplot.transferrable.ImageSelectionTransferable for Images.
 <code>
 ImageSelection imageSelection = new ImageSelection();
 DasCanvas c = parent.applicationModel.canvas;
 Image i = c.getImage(c.getWidth(), c.getHeight());
 imageSelection.setImage(i);
 Clipboard clipboard = Toolkit.getDefaultToolkit().getSystemClipboard();
 clipboard.setContents(imageSelection, ImageSelection.getNullClipboardOwner() )
 </code>
ImageSelection( )


***
<a name="createTransferable"></a>
# createTransferable
createTransferable( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a> comp ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/Transferable.html">java.awt.datatransfer.Transferable</a>



### Parameters:
comp - a JComponent

### Returns:
java.awt.datatransfer.Transferable


<a href="https://github.com/autoplot/dev/search?q=createTransferable&unscoped_q=createTransferable">[search for examples]</a>

***
<a name="getNullClipboardOwner"></a>
# getNullClipboardOwner
getNullClipboardOwner(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/ClipboardOwner.html">java.awt.datatransfer.ClipboardOwner</a>



### Returns:
java.awt.datatransfer.ClipboardOwner


<a href="https://github.com/autoplot/dev/search?q=getNullClipboardOwner&unscoped_q=getNullClipboardOwner">[search for examples]</a>

***
<a name="getSourceActions"></a>
# getSourceActions
getSourceActions( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a> c ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a>



### Parameters:
c - a JComponent

### Returns:
int


<a href="https://github.com/autoplot/dev/search?q=getSourceActions&unscoped_q=getSourceActions">[search for examples]</a>

***
<a name="getTransferData"></a>
# getTransferData
getTransferData( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a> flavor ) &rarr; Object



### Parameters:
flavor - a DataFlavor

### Returns:
java.lang.Object


<a href="https://github.com/autoplot/dev/search?q=getTransferData&unscoped_q=getTransferData">[search for examples]</a>

***
<a name="getTransferDataFlavors"></a>
# getTransferDataFlavors
getTransferDataFlavors(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a>



### Returns:
java.awt.datatransfer.DataFlavor[]


<a href="https://github.com/autoplot/dev/search?q=getTransferDataFlavors&unscoped_q=getTransferDataFlavors">[search for examples]</a>

***
<a name="importData"></a>
# importData
importData( <a href="https://docs.oracle.com/javase/9/docs/api/javax/swing/JComponent.html">javax.swing.JComponent</a> comp, <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/Transferable.html">java.awt.datatransfer.Transferable</a> t ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
comp - a JComponent
<br>t - a Transferable

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=importData&unscoped_q=importData">[search for examples]</a>

***
<a name="isDataFlavorSupported"></a>
# isDataFlavorSupported
isDataFlavorSupported( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/datatransfer/DataFlavor.html">java.awt.datatransfer.DataFlavor</a> flavor ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Parameters:
flavor - a DataFlavor

### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isDataFlavorSupported&unscoped_q=isDataFlavorSupported">[search for examples]</a>

***
<a name="setImage"></a>
# setImage
setImage( <a href="https://docs.oracle.com/javase/9/docs/api/java/awt/Image.html">java.awt.Image</a> i ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
i - a Image

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setImage&unscoped_q=setImage">[search for examples]</a>

