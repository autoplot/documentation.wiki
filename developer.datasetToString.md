Purpose: lock down behavior of toString in QDataSet

Audience: developers and power users

# Introduction

A script of Sebastian's uses the rank zero toString() to grab the
formatted value and insert it into a vap+inline URI:

`ds=&nbsp;dataset('2015-01-01T00:00')`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.NAME,&nbsp;'startTime'&nbsp;)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;startTime=2015-01-01T00:00:00.000Z`  
  
`dsst=&nbsp;ds.toString()`  
`i=&nbsp;dsst.index('=')`  
`print&nbsp;dsst[i+1:]`

I've been thinking for a while about what the toString method should
print for toString on a rank 0 dataset. This is loose and colloquial,
but clearly this code from the wild shows that some thought and
standardization is needed.

Note that just about every dataset implementation uses
org.virbo.dataset.DataSetUtil.toString( QDataSet ds ) to represent the
dataset.

# Rank 0 Datasets

Note that Datums and Rank 0 datasets are very similar, and should be the
same where they can be. For example, the output of the script:

`datm=&nbsp;datum('2015-01-01T00:00')`  
`ds=&nbsp;dataset('2015-01-01T00:00')`  
`dsn=&nbsp;putProperty(&nbsp;copy(ds),&nbsp;QDataSet.NAME,&nbsp;'dsn'&nbsp;)`  
`print&nbsp;'Datum:&nbsp;',&nbsp;datm`  
`print&nbsp;'Dataset:&nbsp;',&nbsp;ds`  
`print&nbsp;'Named&nbsp;Dataset:&nbsp;',&nbsp;dsn`

is:

`Datum:&nbsp;&nbsp;2015-01-01T00:00:00.000Z`  
`Dataset:&nbsp;&nbsp;2015-01-01T00:00:00.000Z`  
`Named&nbsp;Dataset:&nbsp;&nbsp;dsn=2015-01-01T00:00:00.000Z`

So note there's a strange behavior where if the dataset is named then
the name is reported. Note also that it becomes somewhat ambiguous how
to get the formatted value out of the dataset, whether it is named or
not.

Since toString() must always be considered a human-readable function, so
this is somewhat colloquial, I suggest that this logic be continued and
the following logic should always work:

`dsst=&nbsp;ds`  
`i=&nbsp;dsst.find('=')`  
`print&nbsp;dsst[(i+1):]`

Note this logic happens to work for both cases, because of the +1.

When the dataset is an enumeration, then the value without the name
property (name=) should be returned.

Several years ago a new rank 0 accessor "svalue" was introduced, which
will give a string representation of the rank 0 data. "print
dsn.svalue()" shows the value without printing the name.

# Rank N datasets

When data is rank 1 or more, the toString method should show the dataset
name, the dimensions, and the units of the data.

`ds=&nbsp;zeros(4,3)`  
`ds.putProperty(&nbsp;QDataSet.NAME,&nbsp;'ds'&nbsp;)`  
`ds.putProperty(&nbsp;QDataSet.UNITS,&nbsp;Units.MeV&nbsp;)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;ds[4,3]&nbsp;(MeV)`

The dimensions printed imply that the data is a QUBE (all 4 records have
length 3). When the data is not a qube, then the dimensions of the 0th
record are printed with an asterisk (\*):

`ds1=&nbsp;zeros(4,3)`  
`ds1.putProperty(&nbsp;QDataSet.NAME,&nbsp;'ds1'&nbsp;)`  
`ds1.putProperty(&nbsp;QDataSet.UNITS,&nbsp;Units.MeV&nbsp;)`  
`ds2=&nbsp;zeros(4,5)`  
`ds2.putProperty(&nbsp;QDataSet.NAME,&nbsp;'ds2'&nbsp;)`  
`ds2.putProperty(&nbsp;QDataSet.UNITS,&nbsp;Units.MeV&nbsp;)`  
`ds=&nbsp;join(ds1,ds2)`  
`ds.putProperty(&nbsp;QDataSet.NAME,&nbsp;'ds'&nbsp;)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;ds[2,4*,3*]&nbsp;(MeV)`

Datasets without a name may appear with the implicit name "dataset," for
example:

`ds=&nbsp;zeros(4,3)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;dataset[4,3]&nbsp;(dimensionless)`

Note too that dataset should appear as "dataset" and not "dataSet" (I
could break out into a rant here about where camel case should be used
and where everything should be lower case: xAxis vs xaxis. Autoplot vs
AutoPlot. starttime vs startTime. timerange vs timeRange. QDataSet vs
QDataset.)

# value and slice

The method slice was introduced several years after QDataSet was begun,
and it's proved to be useful as a method for grabbing values with all
their metadata. This should be encouraged.

The svalue method will show a string representation of the rank 0 data
set. The capability LongReadAccess provides a means of reading the
values of longs, when available.

`from&nbsp;org.das2.qds&nbsp;import&nbsp;LongReadAccess`  
`ds=&nbsp;getDataSet('vap+cdaweb:ds=RBSP-A_DENSITY_EMFISIS-L4&amp;filter=rbsp&amp;id=y&amp;timerange=2019-10-12')`  
`tt=&nbsp;xtags(ds)`  
`ll=&nbsp;tt.capability(LongReadAccess)`  
`print&nbsp;ll.lvalue(0)`

# bins datasets

Bins datasets have a special case that is used often, where
BINS\_0='min,max'. This should be formatted as a DatumRange would be.

`ds=&nbsp;dataset([0,3600])`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.UNITS,&nbsp;Units.t2000&nbsp;)`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.BINS_0,&nbsp;QDataSet.VALUE_BINS_MIN_MAX&nbsp;)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;&quot;2000-01-01&nbsp;0:00&nbsp;to&nbsp;1:00&quot;`

`ds=&nbsp;dataset([[0,3600],[7200,9800],[86400-3600,86400]])`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.UNITS,&nbsp;Units.t2000&nbsp;)`  
`ds=&nbsp;putProperty(&nbsp;ds,&nbsp;QDataSet.BINS_1,&nbsp;QDataSet.VALUE_BINS_MIN_MAX&nbsp;)`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;&quot;dataset[3,min&nbsp;max]&nbsp;(t2000)&quot;`

# commas and semicolons

When it is appealing to separate items within a label by a comma, then a
semicolon should be used to delimit the dimensions. This is to make way
for BUNDLES, where it would be nice to show each column name.

`ds=&nbsp;getDataSet('`&lt;http://autoplot.org/data/crres_orbits.dat?bundle=&gt;`:')`  
`print&nbsp;ds&nbsp;&nbsp;#&nbsp;prints&nbsp;&quot;dataset[1061,DEPEND_1=3]&nbsp;(dimensionless)&quot;&nbsp;&nbsp;&nbsp;`  
`#&nbsp;this&nbsp;should&nbsp;print&nbsp;&quot;dataset[1061;st,en,orbit]&quot;`

TODO: why is the events mode not automatically detected for this file?

