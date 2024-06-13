Purpose: Lead the audience through the use of Jython scripts and data
sources.

Audience: Scientists and students looking for an introduction to
scripting.

# Introduction

Autoplot includes Jython scripting as a way to both read in strange data
formats and to make scripts that control the application. For example,
suppose you have found the data you want, but the sign needs to be
flipped. You could easily load the data, negate the data, and plot the
data in a script:

`ds=&nbsp;getDataSet(&nbsp;'vap+cdaweb:ds=DE2_PLASMA500MS_LANG&amp;id=satPotential&amp;timerange=1983-02-16'&nbsp;)`  
`ds=&nbsp;-ds`  
`plot(&nbsp;ds&nbsp;)`  
`dom.plots[0].title='-1&nbsp;*&nbsp;Spacecraft&nbsp;Potential'`

Also scripts can serve as a new data source. In this case, instead of
loading a URI like
vap+cdaweb:ds=DE2\_PLASMA500MS\_LANG\&id=satPotential\&timerange=1983-02-16,
you would point to the script itself. The following script does
essentially the same thing, but defines a new data source:

`ds=&nbsp;getDataSet(&nbsp;'vap+cdaweb:ds=DE2_PLASMA500MS_LANG&amp;id=satPotential&amp;timerange=1983-02-16'&nbsp;)`  
`ds=&nbsp;-ds`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.TITLE,&nbsp;'-1&nbsp;*&nbsp;Spacecraft&nbsp;Potential'&nbsp;)`  
`result=&nbsp;ds`

This script could then be saved to the name "/tmp/flipsign.jyds" and the
script could be run by typing this name into the URI address bar.

# First play with scripts

Let's make a control that loads in our favorite dataset and applies a
filter to the timeseries.

Enable the script tab and the console tab. The script tab is a
convenient Jython editor, and the console is a useful place to print
debugging information.

First here's a script that applies the Butterworth filter to a time
series:

`magz=&nbsp;getDataSet(&nbsp;'`&lt;http://emfisis.physics.uiowa.edu/Flight/RBSP-A/Quick-Look/2013/01/16/rbsp-a_magnetometer_uvw_emfisis-Quick-Look_20130116_v1.2.1.cdf?Mag&amp;slice1=2&gt;`',&nbsp;monitor&nbsp;)`  
`from&nbsp;org.das2.math.filter&nbsp;import&nbsp;Butterworth`  
`myfilter=&nbsp;Butterworth(&nbsp;magz,&nbsp;2,&nbsp;datum('10&nbsp;Hz'),&nbsp;False&nbsp;)`  
`result=&nbsp;myfilter.filter()`  
`plot(&nbsp;result&nbsp;)`

The first line goes and gets the data, providing feedback via the
monitor. This is a progress monitor that is made available to the
script, which will communicate the activity of slow processes to users
who want to know that something is happening.

You can apply an FFT to the data as well:

`plot(&nbsp;1,&nbsp;fftPower(&nbsp;result,128,&nbsp;monitor&nbsp;)&nbsp;)`

What's the "1" argument to the plot function? It's a way to allow
plotting to multiple plots. These are basically identifiers for "slots"
you can put the data in to, where 0 is the top, and it will add plots
below until a slot is made. (It's a bit more complex than this, but this
is a sufficient description for now. What is really happening is that
slots are added for data, and then plots are added to point at the given
slot. You can also load a vap with the slots identified already, or use
the "setLayout(n,m)" to get a more useful layout.

Now let's add a control to the script. This is done with a call to the
"getParam" function:

`cutoff=&nbsp;getParam(&nbsp;'cutoff',&nbsp;'10&nbsp;Hz',&nbsp;'The&nbsp;cutoff&nbsp;frequency'&nbsp;)`

This adds a convenient way to pass information into the script. Hitting
the execute button uses the default setting '10 Hz' and the user can
hold shift while pressing the execute button and a parameters GUI is
presented.

# Make this into a menu button

Any script can be added to the Autoplot menu bar, under the tools tab.
Copy the name of the .jy script from the editor and paste it into the
address bar. This brings up the "Run Script" dialog, which shows the
script before it is run. (Scripts can be malicious, for example deleting
local files, so the user ought to inspect them before they are run if
the source is not trusted.) Note there is also a checkbox "Install in
tools folder" that will put an item in the menu. Now whenever the script
is run from the menu bar, the parameters GUI is shown.

