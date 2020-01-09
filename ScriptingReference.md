# complexMultiply

QDataSet complexMultiply(QDataSet ds1,QDataSet ds2)

perform complex multiplication, where the two datasets must have the same rank and must both end with a complex dimension.

### Parameters:
ds1 - ds[2] or ds[n,2] or ds[n,m,2]
<br>ds2 - ds[2] or ds[n,2] or ds[n,m,2]

### Returns:
ds[2] or ds[n,2] or ds[n,m,2]
    
### See Also:
complexConj(QDataSet)



# complexDataset

QDataSet complexDataset(QDataSet realPart,QDataSet imaginaryPart)

create a complex dataset.

### Parameters:
        realPart - the real component.
        imaginaryPart - the complex component.
### Returns:
        complex dataset
### See Also:
        Schemes.rank2ComplexNumbers()


