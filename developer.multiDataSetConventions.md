Ed West and Jeremy were talking about how conventions could be
introduced to support reading in multiple datasets in one pass. For
example, with an ascii file you want to read in Y(T). This is common,
and we support doing this in one pass with DEPEND\_0 keywords. But what
if you also want to read in DEPEND\_1? I've added keywords for this too.
Now someone wants to do similar for the binary reader, but can't until I
implement it. What if instead there were conventions for how these are
specified, and they can be specified uniformly?

Instead of:

`x=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;recOffset=4`  
`y=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;recOffset=8`  
`plot(&nbsp;x,y&nbsp;)`

You would have:

`ds=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;dep0.recOffset=4&amp;recOffset=8`  
`plot(&nbsp;ds&nbsp;)`

This would implicitly create a DEPEND\_0 dataset read in with the same
arguments, except for recOffset. Or more importantly:

`x=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;recOffset=4&amp;byteOffset=16`  
`z=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;recOffset=8&amp;byteOffset=16`  
`y=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;recOffset=8&amp;byteOffset=0&amp;recCount=1`  
`plot(&nbsp;x,y,z&nbsp;)`

becomes:

`ds=&nbsp;vap+bin:/tmp/foo.bin?recLength=16&amp;dep0.recOffset=4&amp;recOffset=8&amp;byteOffset=16&amp;dep1.recCount=1&amp;dep1.byteOffset=0`  
`plot(&nbsp;x,y,z&nbsp;)`

