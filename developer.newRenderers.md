Purpose: Describe how new Renderers are added to Das2.

Audience: Das2 developers and people interested in extending das2.

See also: <http://autoplot.org//developer.renderTypes> which outlines
existing renderer types.

# Introduction

Renderers convert data into pixels for the user.

**Note: This has changed, see the renderer keyword of the plot command**

# Renderer interface

Renderer is an interface for which just one method needs to be
implemented, render. In the render method, a Java2D graphics context is
provided, as well as the x and y axes. A monitor object is provided as
well, but it is typically not used.

The two axes passed in are used to convert data to a horizontal and
vertical coordinates.

`&nbsp;&nbsp;&nbsp;public&nbsp;void&nbsp;render(Graphics&nbsp;g,&nbsp;DasAxis&nbsp;xAxis,&nbsp;DasAxis&nbsp;yAxis,&nbsp;ProgressMonitor&nbsp;mon)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;bds=&nbsp;(QDataSet)&nbsp;ds.property(QDataSet.BUNDLE_1);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Units&nbsp;xunits=&nbsp;(Units)&nbsp;bds.property(QDataSet.UNITS,0);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Units&nbsp;yunits=&nbsp;(Units)&nbsp;bds.property(QDataSet.UNITS,1);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;(&nbsp;int&nbsp;i=0;&nbsp;i&lt;ds.length();&nbsp;i++&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QDataSet&nbsp;ds1=&nbsp;ds.slice(i);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;ix=&nbsp;(int)xAxis.transform(&nbsp;ds1.value(0),&nbsp;xunits&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;iy=&nbsp;(int)yAxis.transform(&nbsp;ds1.value(1),&nbsp;yunits&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;radius=&nbsp;(int)(&nbsp;1.0&nbsp;*&nbsp;(&nbsp;xAxis.transform(&nbsp;ds1.value(0)&nbsp;+&nbsp;ds1.value(2),&nbsp;xunits&nbsp;)&nbsp;-&nbsp;ix&nbsp;)&nbsp;);&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int&nbsp;irgb=&nbsp;(int)ds1.value(3);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.setColor(&nbsp;new&nbsp;Color(irgb)&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.fillOval(&nbsp;ix-radius,&nbsp;iy-radius,&nbsp;radius*2,&nbsp;radius*2&nbsp;);`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}`  
`&nbsp;&nbsp;&nbsp;}`

Rarely do renderers stay this small long, and a fully-developed code is
here:
<https://saturn.physics.uiowa.edu/svn/das2/dasCore/community/autoplot2011/trunk/dasCore/src/test/graph/MyRenderer.java>
. This adds a property "scale" and supports the control property which
is a string property containing the entire state in one string.
<https://saturn.physics.uiowa.edu/svn/das2/dasCore/community/autoplot2011/trunk/dasCore/src/test/graph/DemoAddRender.java>
shows the renderer in use.

# Spectrograms

Note spectrograms need a colorbar as well. This is a property of the
SpectrogramRenderer, which uses the Colorbar to look up color for the
value.

# PitchAngleDistributionRenderer

Just as soon as an interface is designed, it is bent and warped to work
in other use cases. This has happened with the
PitchAngleDistributionRenderer, which warps data which is polar into a
cartesian space.

# Implementing in Jython

Autoplot allows Jython to specify new Renderers. For example:

`reset()`  
`from&nbsp;org.das2.graph&nbsp;import&nbsp;Renderer`  
`from&nbsp;org.das2.datum&nbsp;import&nbsp;EnumerationUnits`  
`class&nbsp;MyRenderer(&nbsp;Renderer&nbsp;):`  
`&nbsp;&nbsp;def&nbsp;render(&nbsp;self,&nbsp;g,&nbsp;xaxis,&nbsp;yaxis,&nbsp;monitor&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;ds=&nbsp;self.getDataSet();`  
`&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;ds1&nbsp;in&nbsp;ds:`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg=&nbsp;ds1.slice(2).toString();&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.drawString(&nbsp;msg,&nbsp;xaxis.transform(&nbsp;datum(&nbsp;ds1.slice(0)&nbsp;)&nbsp;),&nbsp;yaxis.transform(&nbsp;datum(&nbsp;ds1.slice(1)&nbsp;)&nbsp;)&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;`  
`rend=&nbsp;MyRenderer()`  
  
`dsb=&nbsp;DataSetBuilder(&nbsp;2,&nbsp;100,&nbsp;3&nbsp;)`  
`dsb.setUnits(&nbsp;0,&nbsp;Units.us2000&nbsp;)`  
`dsb.setUnits(&nbsp;1,&nbsp;Units.dimensionless&nbsp;)`  
`dsb.setUnits(&nbsp;2,&nbsp;EnumerationUnits(&nbsp;'SCEvent'&nbsp;)&nbsp;)`  
`dsb.putValue(&nbsp;-1,&nbsp;0,&nbsp;'2003-05-10&nbsp;05:00'&nbsp;)`  
`dsb.putValue(&nbsp;-1,&nbsp;1,&nbsp;124.0&nbsp;)`  
`dsb.putValue(&nbsp;-1,&nbsp;2,&nbsp;'on')`  
`dsb.nextRecord()`  
`rend.setDataSet(&nbsp;dsb.getDataSet()&nbsp;)`  
`dom.plots[0].controller.dasPlot.addRenderer(&nbsp;rend&nbsp;)`  
`bind(&nbsp;&nbsp;dom,&nbsp;'timeRange',&nbsp;dom.plots[0].xaxis,&nbsp;'range'&nbsp;)`  
`dom.timeRange=&nbsp;datumRange(&nbsp;'2003-05'&nbsp;)`  
`dom.plots[0].yaxis.range=&nbsp;datumRange('0&nbsp;to&nbsp;140')`

This script, when run, adds a new renderer.

