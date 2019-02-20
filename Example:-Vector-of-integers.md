The following module will define derived types `Vector` and `VectorIterator`:
```
module IntegerVector_mod

#define _type integer
#include "templates/vector.inc"

end module IntegerVector_mod
```

Yes - it really is that easy.   

If you want to export the types under custom names, you can also do this:
```
module IntegerVector_mod

#define _type integer
#define _vector IntegerVector
#define _iterator IntegerVectorIterator
#include "templates/vector.inc"

end module IntegerVector_mod
```




 Here is a small driver program that exercises the module:

```
program VectorIntegerDriver
   use Vector