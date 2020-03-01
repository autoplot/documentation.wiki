# Plot Command

The plot command is modeled off of the plot command from IDL, providing a similar interface.  These try to initialize the plot in a configuration which would give an appearance similar to if it were just entered in 
the address bar, and it is then interactive like any other Autoplot plot.  This command is also used to 
create any of Autoplot's render types, such as spectrograms and lineplots.  

## Basic Usage

| command | description |
| ------ | ------ |
| `plot( uri, title='my plot' )` | plot the URI held in the string "uri", just <br>as if it were entered in the address bar.<br>Title is reset. |
| `plot( ds, title='my plot' )` | plot the data in the symbol "ds" | 


## Keywords (also known as named parameters)
Jython name/value pairs allow control over how the data is plotted.