# complexConj

QDataSet complexConj(QDataSet ds)

return the complex conjugate of the rank 1 or rank 2 QDataSet.

### Parameters:
ds - ds[2] or ds[n,2]
### Returns:
ds[2] or ds[n,2]
### See Also:
<a href='#complexMultiply'>complexMultiply(org.das2.qds.QDataSet, org.das2.qds.QDataSet)</a>

# complexMultiply

QDataSet complexMultiply(QDataSet ds1,QDataSet ds2)

perform complex multiplication, where the two datasets must have the same rank and must both end with a complex dimension.

### Parameters:
ds1 - ds[2] or ds[n,2] or ds[n,m,2]
<br>ds2 - ds[2] or ds[n,2] or ds[n,m,2]

### Returns:
ds[2] or ds[n,2] or ds[n,m,2]
    
### See Also:
<a href='#complexConj'>complexConj(QDataSet)</a>



# complexDataset

QDataSet complexDataset(QDataSet realPart,QDataSet imaginaryPart)

create a complex dataset.

### Parameters:
realPart - the real component.
<br>imaginaryPart - the complex component.

### Returns:
complex dataset

### See Also:
Schemes.rank2ComplexNumbers()
