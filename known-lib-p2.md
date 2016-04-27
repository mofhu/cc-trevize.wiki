# Known libraries

Comparing known libraries for integer programming of Phase II.

## Python libraries

An answer in [stackoverflow](http://stackoverflow.com/questions/26305704/python-mixed-integer-linear-programming) suggests Pulp.

Pyomo and GLPK/python is also noted.

[Cbc](https://projects.coin-or.org/Cbc) is noted as good solver in [cc forum](http://bbs.csdn.net/topics/391932368)
Three main libraries: NetworkX, igraph, and graph-tool

NetworkX is pure Python, so its slower than the other two.
While it's said that PyPy may make it much faster.

igraph has Python, R, and C interface.

[graph-tool](https://graph-tool.skewed.de/performance) claims 
that its performance is the best in large scale test.

links:

- https://www.quora.com/How-are-python-graph-libraries-compared
- http://stackoverflow.com/questions/606516/python-graph-library
- [igraph - c](http://igraph.org/c/)


## More libraries

We have famous Boost Graph Library (BGL) and LEMON in C++.

A more detailed test could be found in:

http://borassisagemath.blogspot.com/2015/06/performance-comparison-of-different.html


