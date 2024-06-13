Purpose: Describe how custom renderers are created in Jython.

Audience: Developers and Scientists comfortable with Jython code.

# Introduction

Autoplot tries to provide a simple plotting tool for common
applications, such as a stack of line and spectrogram plots, and also
more specific applications such as orbit plots and histograms.

To solve a problem for everyone is always more expensive than trying to
solve a particular problem. Jython scripts have been effective at
allowing strange file types to be read, and to support a specific
science workflow.

Translating data into pixels is the task of the PlotElements, and more
specifically the Renderer object of the Das2 library. Autoplot v2017a\_6
makes this easier to do, by allowing custom Jython code to compose
Renderers. This reduces the impact on Autoplot when rarely used
Renderers clutter the application. For example, a rendering mode called
the "PitchAngleDistribution" mode has always existed so that we could
look at this form of data. This is finally being generalized into the
Polar mode and will be hidden, but this rarely used mode could now be
implemented in Jython, keeping the rest of the application clean.

Also, sometimes a quick annotation needs to be added to a plot, and this
can serve that purpose as well. Note the DasCanvas has had methods for
tying in Jython code in its "addTopDecorator" and "addBottomDecorator"
methods. (A decorator is a computer science term, where an object exists
to add a little functionality to another.)

This also provides a route for Renderers to be created externally, where
one of Autoplot's users can write a renderer, prove its usefulness, and
better argue that it should be part of the application itself.

# Adding Custom Renderers

Here's a Jython script defining a vertical histogram:

`from&nbsp;org.das2.graph&nbsp;import&nbsp;Renderer`  
`from&nbsp;java.awt.geom&nbsp;import&nbsp;GeneralPath`  
  
`class&nbsp;HistogramRenderer(&nbsp;Renderer&nbsp;):`  
`&nbsp;&nbsp;&nbsp;def&nbsp;autorange(&nbsp;self,&nbsp;ds&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xr=&nbsp;extent(&nbsp;ds&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yr=&nbsp;extent(&nbsp;ds.property(&nbsp;QDataSet.DEPEND_0&nbsp;)&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bds=&nbsp;join(rescaleRange(xr,-0.1,1.1),rescaleRange(yr,-0.1,1.1))`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;bds`  
  
`&nbsp;&nbsp;&nbsp;def&nbsp;render(&nbsp;self,&nbsp;g,&nbsp;xaxis,&nbsp;yaxis,&nbsp;monitor=None&nbsp;):`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xzero=&nbsp;xaxis.transform(0,xaxis.getUnits())`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ds=&nbsp;self.getDataSet()`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(&nbsp;ds==None&nbsp;):&nbsp;return`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;yds=&nbsp;ds.property(QDataSet.DEPEND_0)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ddy=&nbsp;float(&nbsp;(&nbsp;yds[1]-yds[0]&nbsp;)&nbsp;/&nbsp;2&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cc=&nbsp;self.getColorControl('color',Color.BLUE)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cb=&nbsp;cc.darker()`  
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
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.setColor(&nbsp;cb&nbsp;)`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;g.draw(&nbsp;gp&nbsp;)`  
  
`#&nbsp;demo&nbsp;code&nbsp;below&nbsp;shows&nbsp;its&nbsp;use.`  
`reset()`  
`ds=&nbsp;append(&nbsp;randomn(5334,10000)&nbsp;,&nbsp;3+randomn(5335,20000)&nbsp;)`  
`setCanvasSize(724,460)`  
`plot(&nbsp;ds,&nbsp;xpos='3em,70%-3em',&nbsp;ypos='50px,400px',&nbsp;color=Color.BLUE,&nbsp;renderType='scatter',&nbsp;symbolSize=3&nbsp;)`  
  
`plot(&nbsp;1,&nbsp;histogram(ds,50),&nbsp;xpos='70%+2em,100%-2em',&nbsp;&nbsp;ypos='50px,400px',&nbsp;color=Color.BLUE,&nbsp;`  
`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ydrawTickLabels=False,&nbsp;renderer=&nbsp;HistogramRenderer()&nbsp;)`  

![CustomRendererVertHist.jpg](CustomRendererVertHist.jpg
"CustomRendererVertHist.jpg")

See
<https://github.com/autoplot/dev/blob/master/demos/20190523/demoCustomRenderer.jy>

## Note

  - the plot command has a new "renderer" (not "render") switch. Each
    plot must have its own instance, two plots cannot share an instance.
  - the renderAPI includes a Monitor reference, but this is not used,
    and Renderers should get this job done quickly (\<300ms).
  - the dataset must be retrieved with the self.getDataSet method.
  - self.getColorControl('color',Color.BLUE) gets the color from the
    plotElement's "rendererControl" property, providing a way to control
    it.
  - the example here is a little sloppy with Units, assuming the Axis
    units and data units are the same, and should be updated.
  - the autorange method provides Autoplot with a way to "discover" the
    data with this rendering mode. It is optional, but helps to describe
    what the renderer is intended to do.

## Work to be done

  - icons will be generated automatically, by way of the render method.
  - autoranging multiple Renderers fails.

