# Scripts with Callbacks

Some scripts have "callbacks" where Autoplot calls the script to respond
to human-operator events or other actions.

## Single-Point Digitizer

We want to digitize X,Y points from a data plot. Perhaps this is a
spectrogram with a cutoff, or the top of a peak. We need to make a
call-back which will receive the data points from the Das2 library.

`#&nbsp;title:&nbsp;Add&nbsp;Point&nbsp;Digitizer`  
`#&nbsp;label:&nbsp;Point&nbsp;Digitizer`  
`#&nbsp;Click&nbsp;events&nbsp;are&nbsp;registered&nbsp;on&nbsp;the&nbsp;tab&nbsp;&quot;digitizer.&quot;&nbsp;If&nbsp;the&nbsp;data&nbsp;is&nbsp;a&nbsp;spectrogram,`  
`#&nbsp;report&nbsp;the&nbsp;Z&nbsp;value&nbsp;as&nbsp;well.&nbsp;&nbsp;Note&nbsp;this&nbsp;will&nbsp;not&nbsp;work&nbsp;with&nbsp;the&nbsp;pitch&nbsp;angle&nbsp;distribution.`  
`#&nbsp;This&nbsp;also&nbsp;provides&nbsp;feedback&nbsp;showing&nbsp;the&nbsp;digitized&nbsp;data&nbsp;and&nbsp;the&nbsp;data&nbsp;points&nbsp;selected&nbsp;in&nbsp;the&nbsp;`  
`#&nbsp;digitizer&nbsp;tab.&nbsp;`  
  
`typ=&nbsp;getParam(&nbsp;'typ',&nbsp;'Click',&nbsp;'Digitizer&nbsp;Type',&nbsp;['Click','Key']&nbsp;)`  
  
`from&nbsp;org.das2.components&nbsp;import&nbsp;DataPointRecorder`  
`from&nbsp;org.virbo.dataset&nbsp;import&nbsp;SemanticOps`  
`from&nbsp;org.das2.dataset&nbsp;import&nbsp;DataSetUpdateListener`  
`from&nbsp;org.das2.graph&nbsp;import&nbsp;SpectrogramRenderer`  
`import&nbsp;java.util.HashMap`  
  
`if&nbsp;(&nbsp;len(dom.plotElements)&lt;3&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;uri=&nbsp;dom.dataSourceFilters[0].uri`  
`&nbsp;&nbsp;&nbsp;&nbsp;setLayoutOverplot(3)`  
`&nbsp;&nbsp;&nbsp;&nbsp;plot(0,uri)`  
  
`dpr=&nbsp;DataPointRecorder()`  
  
`addTab(&nbsp;'digitizer',&nbsp;dpr&nbsp;)`  
  
`class&nbsp;MyUpdateListener(&nbsp;DataSetUpdateListener&nbsp;):`  
`&nbsp;&nbsp;&nbsp;def&nbsp;dataSetUpdated(&nbsp;self,&nbsp;e&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ds=&nbsp;dpr.getDataPoints()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;ds`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;ds!=None&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;plot(&nbsp;2,&nbsp;ds[:,0],&nbsp;ds[:,1],&nbsp;color=Color.GRAY,&nbsp;symbolSize=8,&nbsp;lineStyle='none'&nbsp;)&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else:`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;plot(&nbsp;2,&nbsp;&quot;&quot;&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`dpr.addDataSetUpdateListener(&nbsp;MyUpdateListener()&nbsp;)`  
  
`class&nbsp;MySelectionListener(DataSetUpdateListener):`  
`&nbsp;&nbsp;def&nbsp;dataSetUpdated(self,event):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ds=&nbsp;dpr.getSelectedDataPoints()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;ds!=None&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;plot(&nbsp;1,&nbsp;ds[:,0],&nbsp;ds[:,1],&nbsp;color=Color.YELLOW,&nbsp;symbolSize=11,&nbsp;lineStyle='none'&nbsp;)&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else:`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;plot(&nbsp;1,&nbsp;&quot;&quot;&nbsp;&nbsp;)&nbsp;&nbsp;`  
  
`dpr.addSelectedDataSetUpdateListener(&nbsp;MySelectionListener()&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`pp=&nbsp;dom.plots[0].controller.dasPlot`  
  
`from&nbsp;org.das2.event&nbsp;import&nbsp;DataPointSelectorMouseModule`  
`from&nbsp;org.das2.event&nbsp;import&nbsp;CrossHairRenderer`  
  
`dprr=&nbsp;CrossHairRenderer(&nbsp;pp,None,pp.getXAxis(),pp.getYAxis()&nbsp;)`  
`mm=&nbsp;DataPointSelectorMouseModule(&nbsp;pp,&nbsp;None,&nbsp;dprr,&nbsp;'digitizer'&nbsp;)`  
  
`if&nbsp;(&nbsp;typ=='Key'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;mm.setReleaseEvents(False)`  
`&nbsp;&nbsp;&nbsp;mm.setKeyEvents(True)`  
`&nbsp;&nbsp;&nbsp;mm.setDragEvents(False)`  
`else:`  
`&nbsp;&nbsp;&nbsp;mm.setReleaseEvents(True)`  
`&nbsp;&nbsp;&nbsp;mm.setKeyEvents(False)`  
`&nbsp;&nbsp;&nbsp;mm.setDragEvents(False)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`def&nbsp;dataPointSelected(event):`  
`&nbsp;&nbsp;&nbsp;x=&nbsp;event.getX()`  
`&nbsp;&nbsp;&nbsp;y=&nbsp;event.getY()`  
`&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;typ=='Key'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map=&nbsp;java.util.HashMap()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map['key']=&nbsp;event.getPlane('keyChar')`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dpr.addDataPoint(&nbsp;x,&nbsp;y,&nbsp;map&nbsp;)`  
`&nbsp;&nbsp;&nbsp;else:`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dpr.addDataPoint(&nbsp;x,&nbsp;y&nbsp;)`  
`&nbsp;&nbsp;&nbsp;pes=&nbsp;dom.controller.getPlotElementsFor(dom.plots[0])`  
`&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;len(pes)==0&nbsp;):&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setStatus('no&nbsp;data&nbsp;found&nbsp;for&nbsp;plot')`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return`  
`&nbsp;&nbsp;&nbsp;ds=&nbsp;pes[0].controller.getDataSet()`  
`&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;ds==None&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setStatus('nothing&nbsp;plotted')`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;`  
`mm.dataPointSelected=dataPointSelected`  
  
`pp.dasMouseInputAdapter.primaryModule=&nbsp;mm`  
  
`#&nbsp;make&nbsp;sure&nbsp;the&nbsp;focus&nbsp;is&nbsp;on&nbsp;the&nbsp;0th&nbsp;plot&nbsp;element.&nbsp;&nbsp;The&nbsp;2nd&nbsp;will&nbsp;be&nbsp;the&nbsp;selected&nbsp;points&nbsp;and&nbsp;above&nbsp;that&nbsp;is&nbsp;the&nbsp;digitized.`  
`dom.controller.plotElement=&nbsp;dom.plotElements[0]`  
  
`import&nbsp;javax.swing.JOptionPane`  
`if&nbsp;(&nbsp;typ=='Key'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;javax.swing.JOptionPane.showMessageDialog(&nbsp;getViewWindow(),'Click&nbsp;on&nbsp;the&nbsp;plot&nbsp;and&nbsp;press&nbsp;a&nbsp;key,&nbsp;and&nbsp;it&nbsp;will&nbsp;be&nbsp;recorded&nbsp;on&nbsp;the&nbsp;digitizer&nbsp;tab')`  
`else:`  
`&nbsp;&nbsp;&nbsp;javax.swing.JOptionPane.showMessageDialog(&nbsp;getViewWindow(),'Click&nbsp;on&nbsp;the&nbsp;plot,&nbsp;and&nbsp;it&nbsp;will&nbsp;be&nbsp;recorded&nbsp;on&nbsp;the&nbsp;digitizer&nbsp;tab')`  
  
`dom.plots[0].yaxis.autoRange=&nbsp;False`

## Property Change Listener

You can register actions when properties change. For example, suppose
you want to run an analysis the the visible time range. You can add a
property change listener which takes action each time.

`from&nbsp;java.beans&nbsp;import&nbsp;PropertyChangeListener&nbsp;`  
  
`class&nbsp;MyPCL(&nbsp;PropertyChangeListener&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;def&nbsp;propertyChange(&nbsp;self,&nbsp;e&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;e`  
  
`dom.plots[0].xaxis.addPropertyChangeListener(MyPCL())`

Note Jython allows you to state this more succinctly:

`def&nbsp;axisChange(&nbsp;e&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;e`  
  
`dom.plots[0].yaxis.propertyChange=&nbsp;axisChange`

Now let's do something with the property:

`def&nbsp;axisChange(&nbsp;e&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;e.propertyName=='range'&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;'%s&nbsp;-&gt;&nbsp;%s'&nbsp;%&nbsp;(&nbsp;e.oldValue,&nbsp;e.newValue&nbsp;)`  
  
`dom.plots[0].yaxis.propertyChange=&nbsp;axisChange`

Here's a function which adds a callback when a property changes, culling
rapidly occurring events:

`def&nbsp;addPropertyChangeListener(&nbsp;bean,&nbsp;prop,&nbsp;callback&nbsp;):`  
`&nbsp;&nbsp;&nbsp;'add&nbsp;a&nbsp;property&nbsp;change&nbsp;listener&nbsp;to&nbsp;the&nbsp;bean'`  
`&nbsp;&nbsp;&nbsp;from&nbsp;java.beans&nbsp;import&nbsp;PropertyChangeListener`  
`&nbsp;&nbsp;&nbsp;from&nbsp;org.autoplot.util&nbsp;import&nbsp;TickleTimer`  
`&nbsp;&nbsp;&nbsp;class&nbsp;TTPCL(&nbsp;PropertyChangeListener&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;def&nbsp;propertyChange(self,evt):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;'tt&nbsp;propertyChange'`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;invokeLater(&nbsp;callback&nbsp;)`  
`&nbsp;&nbsp;&nbsp;tt=&nbsp;TickleTimer(250,TTPCL())&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;class&nbsp;MyPCL(&nbsp;PropertyChangeListener&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;def&nbsp;propertyChange(self,evt):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;'propertyChange'`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tt.tickle()`  
`&nbsp;&nbsp;&nbsp;bean.addPropertyChangeListener(&nbsp;prop,&nbsp;MyPCL()&nbsp;)`

So with one line we can add a listener:

`def&nbsp;update():`  
`&nbsp;&nbsp;&nbsp;&nbsp;print&nbsp;'it&nbsp;changed'`  
`addPropertyChangeListener(&nbsp;dom.plots[0].xaxis,&nbsp;'range',&nbsp;update&nbsp;)`

## Custom Renderer

Autoplot v2017a\_6 makes it easy to add custom renderers, which convert
data into pixels, in scripts.![customRenderer.png](customRenderer.png
"customRenderer.png")

`from&nbsp;org.das2.graph&nbsp;import&nbsp;Renderer`  
`from&nbsp;java.awt.geom&nbsp;import&nbsp;GeneralPath`  
  
`class&nbsp;HistogramRenderer(&nbsp;Renderer&nbsp;):`  
`&nbsp;&nbsp;&nbsp;def&nbsp;doAutorange(&nbsp;self,&nbsp;ds&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xr=&nbsp;extent(&nbsp;ds&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yr=&nbsp;extent(&nbsp;ds.property(&nbsp;QDataSet.DEPEND_0&nbsp;)&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds=&nbsp;join(rescaleRange(xr,-0.1,1.1),rescaleRange(yr,-0.1,1.1))`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;bds`  
  
`&nbsp;&nbsp;&nbsp;def&nbsp;render(&nbsp;self,&nbsp;g,&nbsp;xaxis,&nbsp;yaxis,&nbsp;monitor&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xzero=&nbsp;xaxis.transform(0,xaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ds=&nbsp;self.getDataSet()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;ds==None&nbsp;):&nbsp;return`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yds=&nbsp;ds.property(QDataSet.DEPEND_0)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ddy=&nbsp;float(&nbsp;(&nbsp;yds[1]-yds[0]&nbsp;)&nbsp;/&nbsp;2&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cc=&nbsp;self.getColorControl('color',Color.BLUE)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gp=&nbsp;GeneralPath()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yd=&nbsp;yaxis.transform(yds[0]-ddy,yaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gp.moveTo(&nbsp;xzero,&nbsp;yd&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;i&nbsp;in&nbsp;range(ds.length()):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;y=&nbsp;yds.value(i)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x=&nbsp;ds.value(i)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xd=&nbsp;xaxis.transform(x,xaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yd=&nbsp;yaxis.transform(y,yaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yd0=&nbsp;yaxis.transform(y-ddy,yaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yd1=&nbsp;yaxis.transform(y+ddy,yaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gp.lineTo(&nbsp;xd,&nbsp;yd0&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gp.lineTo(&nbsp;xd,&nbsp;yd1&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;gp.lineTo(&nbsp;xzero,&nbsp;yd1&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.setColor(&nbsp;cc&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.fill(&nbsp;gp&nbsp;)`  
  
`#&nbsp;demo&nbsp;code&nbsp;below&nbsp;shows&nbsp;its&nbsp;use.`  
`reset()`  
`ds=&nbsp;append(&nbsp;randomn(5334,10000)&nbsp;,&nbsp;3+randomn(5335,20000)&nbsp;)`  
`setCanvasSize(724,460)`  
`plot(&nbsp;ds,&nbsp;xpos='3em,70%-3em',&nbsp;ypos='50px,400px',&nbsp;color=Color.BLUE,&nbsp;renderType='scatter',&nbsp;symbolSize=3&nbsp;)`  
  
`plot(&nbsp;1,&nbsp;histogram(ds,50),&nbsp;xpos='70%+2em,100%-2em',&nbsp;&nbsp;ypos='50px,400px',&nbsp;color=Color.BLUE,&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ydrawTickLabels=False,&nbsp;renderer=&nbsp;HistogramRenderer()&nbsp;)`

## Add Buttons To PngWalkTool

We wanted a faster way to create "QC" (Quality Control) Records, which
tag images as okay or problem. Normally this would take several mouse
clicks per image, so we wanted a faster way to go through the set. This
adds buttons which are short-cuts to the QC buttons.

`pngs&nbsp;=&nbsp;getParam('pngDir',&nbsp;'`&lt;file:///home/jbf/pngwalk/voyager1/&gt;`*.png',&nbsp;'directory&nbsp;to&nbsp;examine')&nbsp;&nbsp;`  
  
`from&nbsp;org.autoplot.pngwalk&nbsp;import&nbsp;PngWalkTool&nbsp;`  
`p=&nbsp;PngWalkTool.start(pngs,&nbsp;getViewWindow())`  
  
`#&nbsp;may&nbsp;need,&nbsp;depending&nbsp;on&nbsp;if&nbsp;QC&nbsp;has&nbsp;already&nbsp;been&nbsp;started...`  
`if&nbsp;not&nbsp;p.isQualityControlEnabled():&nbsp;p.startQC()`  
  
`from&nbsp;javax.swing&nbsp;import&nbsp;JLabel,&nbsp;JPanel,&nbsp;JButton,&nbsp;ImageIcon`  
`from&nbsp;java.awt&nbsp;import&nbsp;FlowLayout`  
`from&nbsp;org.autoplot.pngwalk&nbsp;import&nbsp;PngWalkView,QualityControlRecord`  
  
`def&nbsp;greenAction(evt):&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.setQCStatus(&nbsp;&quot;&quot;,QualityControlRecord.Status.OK&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.sequence.next()`  
`def&nbsp;greyAction(evt):&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.setQCStatus(&nbsp;&quot;&quot;,QualityControlRecord.Status.IGNORE&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.sequence.next()`  
`def&nbsp;redAction(evt):&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.setQCStatus(&nbsp;&quot;&quot;,QualityControlRecord.Status.PROBLEM&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;p.sequence.next()`  
  
`mytl=&nbsp;JPanel()`  
`mytl.setLayout(&nbsp;FlowLayout(&nbsp;FlowLayout.LEFT&nbsp;)&nbsp;)`  
`mytl.add(&nbsp;JButton(&nbsp;ImageIcon(PngWalkView.getResource(&quot;/resources/badge_ok.png&quot;)),actionPerformed=greenAction&nbsp;)&nbsp;)`  
`mytl.add(&nbsp;JButton(&nbsp;ImageIcon(PngWalkView.getResource(&quot;/resources/badge_ignore.png&quot;)),&nbsp;actionPerformed=greyAction&nbsp;)&nbsp;)`  
`mytl.add(&nbsp;JButton(&nbsp;ImageIcon(PngWalkView.getResource(&quot;/resources/badge_problem.png&quot;)),&nbsp;actionPerformed=redAction&nbsp;)&nbsp;)`  
  
`p.addActionComponent(&nbsp;mytl,&nbsp;None&nbsp;)`

# Scripts

## Setting the color of each plot symbol

Suppose you have scatter data which you want to encode with colors.
There are a couple of ways you can do this. The simplest is when there
are just a couple of colors, and you can have two calls with an
overplot. ![scripts\_2.1\_0.png](scripts_2.1_0.png "scripts_2.1_0.png")

`reset()&nbsp;&nbsp;#&nbsp;reset&nbsp;to&nbsp;one&nbsp;empty&nbsp;plot`  
`y=&nbsp;accum(&nbsp;randomn(&nbsp;5334,10000&nbsp;)&nbsp;)&nbsp;&nbsp;#&nbsp;5334&nbsp;is&nbsp;a&nbsp;random&nbsp;seed`  
`t=&nbsp;linspace('2000-01-01T00:00','2000-01-02T00:00',10000)`  
`r=&nbsp;where(&nbsp;y.ge(0.)&nbsp;)`  
`plot(&nbsp;0,&nbsp;t[r],&nbsp;y[r],&nbsp;color='red'&nbsp;)`  
`r=&nbsp;where(&nbsp;y.lt(0.)&nbsp;)`  
`plot(&nbsp;addPlotElement(0),&nbsp;t[r],&nbsp;y[r],&nbsp;color='blue'&nbsp;)`

Sometimes you want to color-code by another dataset, using a colorbar to
transform from Z value to color. The "color scatter" mode does this:
![scripts\_2.1\_1\_1.png](scripts_2.1_1_1.png "scripts_2.1_1_1.png")

`reset()&nbsp;&nbsp;#&nbsp;reset&nbsp;to&nbsp;one&nbsp;empty&nbsp;plot`  
`x=&nbsp;randomn(&nbsp;5334,&nbsp;10000&nbsp;)`  
`y=&nbsp;randomn(&nbsp;5335,&nbsp;10000&nbsp;)&nbsp;&nbsp;`  
`z=&nbsp;sqrt(&nbsp;x**2&nbsp;+&nbsp;y**2&nbsp;)&nbsp;`  
`plot(&nbsp;x,&nbsp;y,&nbsp;z&nbsp;)`

Last, you can use a kludge, where if the z data has units Units.rgbColor
then the Z value specifies the color
directly.![scripts\_2.1\_2.png](scripts_2.1_2.png "scripts_2.1_2.png")

`reset()&nbsp;&nbsp;#&nbsp;reset&nbsp;to&nbsp;one&nbsp;empty&nbsp;plot`  
`x=&nbsp;randomn(&nbsp;5334,&nbsp;10000&nbsp;)`  
`y=&nbsp;randomn(&nbsp;5335,&nbsp;10000&nbsp;)&nbsp;&nbsp;`  
`red=&nbsp;floor(&nbsp;lesserOf(&nbsp;abs(&nbsp;x&nbsp;)&nbsp;/&nbsp;4&nbsp;*&nbsp;256,&nbsp;255&nbsp;)&nbsp;)`  
`blue=&nbsp;floor(&nbsp;lesserOf(&nbsp;abs(&nbsp;y&nbsp;)&nbsp;/&nbsp;4&nbsp;*&nbsp;256,&nbsp;255&nbsp;)&nbsp;)`  
`rgb=&nbsp;rgbColorDataset(&nbsp;red,&nbsp;dataset(0),&nbsp;blue&nbsp;)`  
`plot(&nbsp;x,&nbsp;y,&nbsp;rgb,&nbsp;symbolSize=10&nbsp;)`  
`dom.plots[0].zaxis.visible=&nbsp;False&nbsp;&nbsp;#&nbsp;the&nbsp;Z&nbsp;axis&nbsp;needs&nbsp;to&nbsp;be&nbsp;disabled&nbsp;manually.`

## Histograms and Stats

There are a number of routines which perform statistics and other
reduction on data. For example, the histogram does a histogram of the
data:

`ds=&nbsp;randn(200000)`  
`h=&nbsp;histogram(ds,40)`  
`plot(h)`

You can more precisely specify the bins with:

`ds=&nbsp;randn(200000)`  
`h=&nbsp;histogram(ds,'-10','10','0.1')`  
`plot(h)`

These are in quotes because you might have datums like "-10cc" or
"2017-001".

## Importing New Libraries like Apache Math

I needed the Bessel function to support a SciPy implementation of
Geopack. I can import it using the addToSearchPath command, which can
download and mount a jar.

`import&nbsp;sys`  
`addToSearchPath(sys.path,'`&lt;http://www.trieuvan.com/apache//commons/math/binaries/commons-math3-3.6.1-bin.zip/commons-math3-3.6.1/commons-math3-3.6.1.jar&gt;`',&nbsp;monitor&nbsp;)&nbsp;`  
  
`from&nbsp;org.apache.commons.math3.special&nbsp;import&nbsp;BesselJ`  
  
`print&nbsp;BesselJ(1).value(1.0)&nbsp;&nbsp;#&nbsp;This&nbsp;should&nbsp;be&nbsp;the&nbsp;same&nbsp;as&nbsp;special.J1(1.0)`  
`print&nbsp;BesselJ(1).value(2.0)&nbsp;&nbsp;#&nbsp;This&nbsp;should&nbsp;be&nbsp;the&nbsp;same&nbsp;as&nbsp;special.J1(2.0)`  
`print&nbsp;BesselJ(0).value(1.0)&nbsp;&nbsp;#&nbsp;This&nbsp;should&nbsp;be&nbsp;the&nbsp;same&nbsp;as&nbsp;special.J0(1.0)`  
`print&nbsp;BesselJ(0).value(2.0)&nbsp;&nbsp;#&nbsp;This&nbsp;should&nbsp;be&nbsp;the&nbsp;same&nbsp;as&nbsp;special.J0(2.0)`

