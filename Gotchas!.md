### Constructor initialization-list evaluation order

C++ initializes the fields by the declaration order. So if I want initialization of ```b_``` to depend on initialization of ```a_```  I need to declare ```b_``` ahead of ```a_```. It would be clearer to do this in the body of the constructor instead, in which case I also need a default constructor for ```b_```. Or I can turn on ```-Wreorder``` and check the warnings. Here is a [SO](http://stackoverflow.com/questions/1242830/constructor-initialization-list-evaluation-order) discussion on this.

### Aggregate initialization and {}

Aggregate initialization is the most efficient way to initialize structs for those that [qualify](http://en.cppreference.com/w/cpp/language/aggregate_initialization). But when I embed such a struct A in another class as field a_, the regular initialization syntax for ctor ```a_{a}``` is ambiguous. Compilers will attempt aggregate initialization, so if what I really need is the default move or copy constructor of A I need to write ```a_(a)``` instead.

### All CAPS name could conflict with macros

System headers also define macros in all CAPS. Those that may be used by users are not guarded by leading or trailing underscores. This means all CAPS names can be magically transformed if there is an unintended conflict. I tend to like using all CAPS for enum types. So this is something to watch out for, in addition to the fact that the field names of enums are global (in the namespace).