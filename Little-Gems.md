Many are only applicable to C++11.

1. ```explicit operator bool() const```

  With the ```explicit``` keyword one can control the cast of an object to bool without worrying about its getting implicitly converted for equality testing. Convenient for null testing of lightweight object holding just a pointer.

1. Rvalue reference and universal reference

  We can't take a regular lvalue reference to a temporary object created by an expression so when calling a function that takes a reference to its argument we are forced to create a temporary variable just to hold the object. With rvalue reference (function declares the argument of type &&) we can no longer need to create throw away variables. Even better for template functions, arguments of ```T&&``` type are matched automatically against rvalue or lvalue reference, making it truly universal reference.

  However this onlu works if the compiler needs to infer the type of the reference, which limits this to function templates.