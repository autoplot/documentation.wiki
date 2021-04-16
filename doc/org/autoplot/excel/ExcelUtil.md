# org.autoplot.excel.ExcelUtilUtilties.
ExcelUtil( )


***
<a name="getColumnNumber"></a>
# getColumnNumber
getColumnNumber( <a href="https://docs.oracle.com/javase/9/docs/api/HSSFSheet.html">HSSFSheet</a> sheet, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> id, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> firstRow ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/short.html">short</a>



### Parameters:
sheet - a HSSFSheet
<br>id - a String
<br>firstRow - a int

### Returns:
short


<a href="https://github.com/autoplot/dev/search?q=getColumnNumber&unscoped_q=getColumnNumber">[search for examples]</a>

***
<a name="getColumns"></a>
# getColumns
getColumns( <a href="https://docs.oracle.com/javase/9/docs/api/HSSFWorkbook.html">HSSFWorkbook</a> wb, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> ssheet, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> firstRowString, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>

inspect the first row for columns.  Strings may be picked up as labels if the
 next row contains values.

### Parameters:
wb - a HSSFWorkbook
<br>ssheet - the sheet name
<br>firstRowString - the firstRow or null.
<br>mon - a ProgressMonitor

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/util/Map.html">java.util.Map</a>


<a href="https://github.com/autoplot/dev/search?q=getColumns&unscoped_q=getColumns">[search for examples]</a>

***
<a name="getSheets"></a>
# getSheets
getSheets( <a href="https://docs.oracle.com/javase/9/docs/api/HSSFWorkbook.html">HSSFWorkbook</a> wb, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/datasource/CompletionContext.html">org.autoplot.datasource.CompletionContext</a> cc, <a href="http://www-pw.physics.uiowa.edu/~jbf/autoplot/doc/org/das2/util/monitor/ProgressMonitor.html">ProgressMonitor</a> mon ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>



### Parameters:
wb - a HSSFWorkbook
<br>cc - a CompletionContext
<br>mon - a ProgressMonitor

### Returns:
java.util.List


<a href="https://github.com/autoplot/dev/search?q=getSheets&unscoped_q=getSheets">[search for examples]</a>

