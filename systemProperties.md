Purpose: describe system properties that can be set.

This should be a copy of code in AutoplotUtil.java, and this file is
created in USER/autoplot\_data/config/system.properties .

`#&nbsp;Autoplot&nbsp;loads&nbsp;these&nbsp;system&nbsp;properties&nbsp;on&nbsp;startup.&nbsp;&nbsp;See&nbsp;`&lt;http://autoplot.org/systemProperties&gt;`.&nbsp;&nbsp;These&nbsp;are&nbsp;used&nbsp;to&nbsp;provide&nbsp;alternate`  
`#&nbsp;behavior&nbsp;to&nbsp;groups&nbsp;and&nbsp;to&nbsp;allow&nbsp;users&nbsp;to&nbsp;experiment&nbsp;with&nbsp;new&nbsp;features.`  
  
`#&nbsp;reference&nbsp;cache&nbsp;allows&nbsp;some&nbsp;URIs&nbsp;to&nbsp;be&nbsp;resolved&nbsp;once&nbsp;per&nbsp;plot.`  
`#enableReferenceCache=true`  
  
`#&nbsp;use&nbsp;new&nbsp;LANL-requested&nbsp;Nearest&nbsp;Neighbor&nbsp;rebinning&nbsp;that&nbsp;looks&nbsp;at&nbsp;bin&nbsp;boundaries.`  
`#useLanlNearestNeighbor=true`  
  
`#&nbsp;do&nbsp;check&nbsp;on&nbsp;index&nbsp;and&nbsp;rank&nbsp;with&nbsp;commonly&nbsp;used&nbsp;datasets,&nbsp;at&nbsp;a&nbsp;slight&nbsp;performance&nbsp;cost.`  
`#rangeChecking=true`  
  
`#email&nbsp;RTEs&nbsp;by&nbsp;default,&nbsp;instead&nbsp;of&nbsp;HTTP&nbsp;POST,&nbsp;when&nbsp;firewall&nbsp;prohibits&nbsp;put&nbsp;calls.`  
`#autoplot.emailrte=true`  
  
`#&nbsp;use&nbsp;wget&nbsp;to&nbsp;download&nbsp;data&nbsp;instead&nbsp;of&nbsp;Java's&nbsp;built-in&nbsp;network&nbsp;protocols.&nbsp;Should&nbsp;be&nbsp;command&nbsp;line&nbsp;or&nbsp;empty.`  
`#AP_WGET=/usr/local/wget`  
  
`#&nbsp;use&nbsp;curl&nbsp;to&nbsp;download&nbsp;data&nbsp;instead&nbsp;of&nbsp;Java's&nbsp;built-in&nbsp;network&nbsp;protocols.&nbsp;Should&nbsp;be&nbsp;command&nbsp;line&nbsp;or&nbsp;empty.`  
`#AP_CURL=/usr/bin/curl`  
  
`#&nbsp;provide&nbsp;option&nbsp;in&nbsp;save&nbsp;dialog&nbsp;to&nbsp;embed&nbsp;data&nbsp;within&nbsp;a&nbsp;zip&nbsp;file.`  
`#allowEmbedData=true`  
  
`#&nbsp;don't&nbsp;show&nbsp;icon&nbsp;in&nbsp;legend&nbsp;when&nbsp;there&nbsp;is&nbsp;only&nbsp;one&nbsp;renderer`  
`#reluctantLegendIcons=true`  
  
`#&nbsp;monitor&nbsp;the&nbsp;event&nbsp;thread&nbsp;for&nbsp;hangs.`  
`#enableResponseMonitor=true`  
  
`#&nbsp;turn&nbsp;off&nbsp;certificate&nbsp;checks.`  
`#noCheckCertificate=true`

Note that some of these properties are now enabled by default. For
example, referenceCaching is a mature feature that is enabled by
default.

These are read in the code (or Jython scripts) using System.getProperty
calls like:

`if&nbsp;(&nbsp;&quot;true&quot;.equals(&nbsp;System.getProperty(&quot;useLanlNearestNeighbor&quot;,&quot;false&quot;)&nbsp;)&nbsp;)&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;nn=&nbsp;SpectrogramRenderer.RebinnerEnum.lanlNearestNeighbor;`  
`}&nbsp;else&nbsp;{`  
`&nbsp;&nbsp;&nbsp;&nbsp;nn=&nbsp;SpectrogramRenderer.RebinnerEnum.nearestNeighbor;`  
`}`

