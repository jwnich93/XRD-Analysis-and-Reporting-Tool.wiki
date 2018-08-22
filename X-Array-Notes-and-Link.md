### X-Array Overview/Examples - http://xarray.pydata.org/en/stable/examples/quick-overview.html# 

* Illustrates the ease in which you can read in arrays and perform numpy style calculations

* Inter oper-ability with Pandas

### Example
# like in pandas, values is a numpy array that you can modify in-place
In [8]: data.values
Out[8]: 
array([[-1.295,  0.414,  0.277],
       [-0.472, -0.014, -0.363]])

In [9]: data.dims
Out[9]: ('x', 'y')

In [10]: data.coords
Out[10]: 
Coordinates:
  * x        (x) <U1 'a' 'b'

# you can use this dictionary to store arbitrary metadata
In [11]: data.attrs
Out[11]: OrderedDict()