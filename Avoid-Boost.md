If you ```g++ -E``` or ```clang++ -E``` (remember to pipe to less or redirect to file as well) a one-liner like
```
#include <boost/network.hpp>
```
and ```wc``` on the output you will likely find something like
```
$ wc test1
  279506   897765 10174700 test1
```
If you use a Clang based completer also check the preamble file generated:
```
-rw-r--r-- 1 haitao None 118393832 Oct  9 15:18 /home/haitao/AppData/Local/Temp/preamble-fae90a.pch
```
No wonder all your tool chains are creaking and feeling sluggish ever since you added Boost as a dependency. With all the template magic if you run into any issue here how are you going to debug it? If you have a Boost expert on hand that you are happy to keep on the payroll well by all means keep on using Boost. For me STL is enough of generic programming and I will look to smaller specialized libraries (Gumbo for HTML parsing, PugiXML for XML parsing) or frameworks that are better compartmentalized and easier to understand (like Poco) for my needs.

Note: ```boost/network.hpp``` is not in the official boost distribution but a separate cpp-netlib library that depends on Boost Asio.