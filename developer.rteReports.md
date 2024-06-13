Purpose: Describe RTE reporting.

# Introduction

RTE (Runtime Exception) reporting has proved a very effective way to
maintain Autoplot. When users hit a runtime exception, they can submit a
report that provides Autoplot developers with information about the
error.

# How is the report generated

The RTE report is an XML document that is uploaded to a server, which is
presently <http://papco.org/RTEReceiver/LargeUpload.jsp>. Some servers
don't allow posts, so the user may save the report to a file that is
sent via email.

# What is recorded

  - applicationId= autoplot
  - user comments, which are free text entered by the user to describe
    the bug.
  - userName, guessed from java properties
  - email, if the user provides
  - the current URI autoplot has in the focus bar
  - buildinfos, which are tags that can be used to recover the source.
    (Not tested.)
  - platform info, including: java.version, java,vendor, os.name,
    os.arch, os.version, runtime.freeMemory, etc.
  - exception that raised the dialog, including the stack trace
  - .vap file of the current state
  - states, which are undo information showing how they got there
  - screenshot, optional.

# How to use this report

## get the screenshot

The screenshot is encoded with uuencode, and the command uudeview is
useful:

`unix&gt;&nbsp;uudeview&nbsp;rte_0751346092_20120808_212159_usern.xml`  
`Loaded&nbsp;from&nbsp;rte_0751346092_20120808_212159_usern.xml:&nbsp;''&nbsp;(UNKNOWN.001):&nbsp;&nbsp;part&nbsp;-1&nbsp;&nbsp;&nbsp;Base64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`  
`Found&nbsp;'UNKNOWN.001'&nbsp;State&nbsp;16&nbsp;Base64&nbsp;Parts&nbsp;1&nbsp;OK`  
`unix&gt;&nbsp;mv&nbsp;UNKNOWN.001&nbsp;UNKNOWN.001.png`  
`unix&gt;&nbsp;eog&nbsp;UNKNOWN.001.png`

## load the vap

The vap file within the report can be loaded by renamimg the exception
report and loading it:

`unix&gt;&nbsp;cp&nbsp;rte_0751346092_20120808_212159_usern.xml&nbsp;rte_0751346092_20120808_212159_usern.xml.vap`

and then in autoplot load this vap. This works because the vap-loading
code looks for exception report files and handles them specially. Also
you can prefix the URL with "vapfile:" to force load of a resource as a
vap file.

