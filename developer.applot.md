Audience: IDL users wishing to plot data in Autoplot from IDL.

# Introduction

The IDL program applot is intended to allow autoplot to replace many
cases where IDL's plot command would be used. The goal is that

`IDL&gt;&nbsp;plot,&nbsp;x,&nbsp;y`

would be replaced with

`IDL&gt;&nbsp;applot,&nbsp;x,&nbsp;y`

and the data is packed up and sent over to Autoplot for plotting. This
plot in Autoplot is then interactive and avoids disturbing IDL's state.

Here is the script which should be run in IDL:
<https://svn.code.sf.net/p/autoplot/code/autoplot/trunk/VirboAutoplot/src/external/applot.pro>.
This should be downloaded and compiled in the IDL session. Autoplot is
then started, and it's server enabled using Options-\>Enable
Feature-\>Server, and use the default port 12345.

# Example

`Unix&gt;&nbsp;wget&nbsp;`&lt;https://autoplot.svn.sourceforge.net/svnroot/autoplot/autoplot/trunk/VirboAutoplot/src/external/applot.pro&gt;  
`Unix&gt;&nbsp;idl`  
`IDL&gt;&nbsp;.comp&nbsp;applot`  
`IDL&gt;&nbsp;;&nbsp;ensure&nbsp;that&nbsp;the&nbsp;server&nbsp;mode&nbsp;is&nbsp;enabled&nbsp;on&nbsp;Autoplot&nbsp;via&nbsp;[menubar]-&gt;Options-&gt;Enable&nbsp;Feature-&gt;Server`  
`IDL&gt;&nbsp;applot,&nbsp;dist(200)`  
`IDL&gt;&nbsp;applot,&nbsp;findgen(200),&nbsp;sin(findgen(200))`  
`IDL&gt;&nbsp;applot,&nbsp;findgen(200),&nbsp;sin(findgen(200)),&nbsp;xunits='seconds&nbsp;since&nbsp;2001-011T00:00'`

# Discussion

## How it works

The script works by saving the data into a das2stream, which is
das2/Autoplot's serialized data format, and sending over to Autoplot via
the /tmp directory. Autoplot's server is used to tell it to plot the
file.

# Problems

  - applot.pro has code to start up Autoplot from IDL that should be
    updated. It assumes Windows and a fixed path for java, and the
    CLASSPATH variable isn't used.

