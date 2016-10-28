#Overview
libscriptobject is a C++ library allowing applications to store scriptable objects and arrays and expose them to embedded scripting engines.

libscriptobject stores the objects on your C++ application's heap, not in the scripting engines heap, therefore it works very well when you have very large numbers of scriptable objects which would not normally fit inside the managed memory space of a scripting engine.

Unlike C++ types scriptable objects are created at runtime. They are self-describing allowing callers to discover the number of fields, their names and their types dynamically.