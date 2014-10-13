If you ```g++ -E``` or ```clang++ -E``` (remember to pipe to less or redirect to file as well) a one-liner like
```
#include <boost/network.hpp>
```
and ```wc``` on the output you will likely find something like
```
$ wc test1
  279506   897765 10174700 test1
```
No wonder all your tool chains are creaking and feeling sluggish ever since you added Boost as a dependency.