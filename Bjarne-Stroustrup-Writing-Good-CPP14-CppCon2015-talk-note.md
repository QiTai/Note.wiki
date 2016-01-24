### Lower-level rules
+ Use `T*` or `owner<T*>` to designate a single object
+ Prefer initialization to assignment in constructors
+ Always initialize an object

### Some rules using the GSL(Guideline Support Library)
+ Never transfer ownership by a raw pointer(T*)
	+ Use an ownership pointer( e.g. `unique_ptr<T>`) or `owner<T*>`
+ Declare a pointer that may not be the nullptr as not_null
	+ e.g `not_null<int*>`
+ Do not pass an array as a single pointer
	+ Use a handle type, `vector<T>` or `array_view<T>`

### Have you gone mad? (No)
+ We attack the most common and the most serious sources of errors
+ We eliminate whole classes of errors
	+ Eliminate resource leaks
		+ Without loss of performance
	+ Eliminate dangling pointers
		+ Without loss of performance
	+ Eliminate out-of-range access
		+ With minimal cost
+ Tool support is essential
	+ Static analysis
	+ Support library(tiny)
	+ Reinforce the type system

### Core Rules
+ Some people will not be able to apply all rules
	+ At least initially
	+ Gradually adoption will be very common
+ Many people will need additional rules
	+ For specific needs
+ We initially focus on the core rules
	+ The ones we hope that everyone eventually could benefit from
+ **The core of the core**
	+ **No leaks**
	+ **No dangling pointers**
	+ **No type violations through pointers**

### No resource leaks
+ We know how
	+ Root every object in a scope
		+ `vector<T>`
		+ `string`
		+ `ifstream`
		+ `unique_ptr<T>`
		+ `shared_ptr<T>`
	+ RAII
		+ "No naked new"
		+ "No naked delete"

### Dangling pointers-the problem
+ One nasty variant of the problem
```cpp
void f(X* p) {
	//...
	delete p;      //bad: delete non-owner
}
void g() {
	X* q = new X;  //bad: assign object to non-owner
	f(q);
	//...
	q.use()    //Ouch! Read scramble random memory
}
```

### Dangling pointers
+ We must eliminate dangling pointers
	+ Or type safety is compromised
	+ Or memory safety is compromised
	+ Or resource safety is compromised
+ Eliminated by a combination of rules
	+ Disinguish owners from non-owners
	+ Assume raw pointers to be non-owners
	+ Catch all attempts for a pointer to "escape" into a scope enclosing its owner's scope
		+ `return, throw, out-parameters, long-lived containers`
	+ Something that holds an owner is an owner
		+ E.g. `vector<owner<int*> >, owner<int*>[]`

### How do we represent ownership?
+ High-level: Use an ownership abstraction
+ Low-level: mark owning pointer owner
	+ An owner must be deleted or passed to another owner
	+ An non-owner may not be deleted

### How do we represent ownership
+ Mark an owning T* : `owner<T*>`
	+ Initial idea
		+ `owner<T*>` would hold a T* and an "owner bit"
		+ Costly: bit manipulation
		+ Not ABI compatible
		+ Not C compatible
	+ So our GSL `owner` is
		+ A handle for static analysis
		+ Documentation
		+ Not a type with its own operations
		+ Cost free: No run-time cost(time or space)
		+ ABI compatible
		+ `template<typename T> owner = T;`


### GSL:  `owner<T>` *To Delve into :joy:*
+ How do we implement ownership abstraction?
```cpp
template<SemiRegular T>
class vector {
	owner<T*> elem;        //the anchors the allocated memory
	T* space;              //just a position indicator
	T* end;                //just a position indicator
	//...
};
```
+ `owner<T*>` is just an alias for `T*`

+ How about code we cannot change?
```cpp
void foo(owner<int*>);
void f(owner<int*> p, int* q, owner<int*> p2, int* q2) {
	foo(p);             // OK: transfer ownership
	foo(q);             // bad: q is not an owner
	delete p2;          // necessary
	delete q2;          // bad: not an owner
```
+ A static analysis tool can tell us where our code mishandles ownership

### Owner is a low-level mechanism
+ Use proper ownership abstraction
	+ e.g. `unique_ptr and vector`
		+ Implemented using owner
+ owner is intended to simplify static analysis
	+ owners in application code is a sign of a problem
		+ Usually, C-style interfaces


### GSL - `array_view<T>`
+ Common style
```cpp
void f(int* p, int n);
int a[100];
//...
f(a, 100);
f(a, 1000);  //likely disaster
```
+ Better 
```cpp
void f(array_view<int> a);
int a[100];
/...
f(array_view<int> {a};);
f(a);
f(a, 1000);  //easily checkable
```
+ "Make simple things simple"
	+ Simpler than "old style"
	+ Shorter
	+ At least faster
	+ Sometimes using the GSL
	+ Sometimes using the STL

###  `nullptr` problems
+ Mixing nullptr and pointers to objects
+ Requires (systematic) checking
+ Caller
```cpp
void f(char*);
f(nullptr);        //OK?
```
+Implementer
```cpp
void f(char* p) {
	if (p == nullptr) //necessary?
		//...
}
```

### GSL- not_null<T>
+ Caller
```cpp
void f(not_null<char*>);
f(nullptr);   //obvious error:caught by static analysis
char* p = nullptr;
f(p);        //constructor for not_null catch the error
```
+ Implementer
```cpp
void f(not_null<char*> p) {
	//if (p == nullptr) // not necessary
	//...
}
```

+ `not_null<T>`
	+ A simple, small class
	+ `not_null<T*>` is `T*` except that it cannot hold nullptr
	+ Can be used as input to analyzers
		+ Minimize run-time checking
	+ Checking can be "debug only"
	+ For any T that can be compared to nullptr
		+ e.g. `not_null<array_view<T>>`

### To summazie
+ Type and resource safety:
	+ RAII (scoped objects with constructors and deconstructors)
	+ No dangling pointers
	+ No leaks (track ownership pointers)
	+ Eliminate range errors
	+ Eliminate nullptr dereference
+ That done we attack other sources of problems
	+ Logic erros
	+ Performance bugs
	+ Maintenance hazards
	+ Verbosity

### Misuses of smart pointers
+ "Smart pointers" are popular
	+ To represent ownership
	+ To avoid dangling pointers.
+ “Smart pointers" are overused
	+ Can be expensive e.g. `shared_ptr`
	+ Can mess up interfaces otherwise simple functions
	+ Often, we don't need a pointer
		+ Scoped objects
		+ We need pointers
			+ For OO interfaces
			+ When we need to change the object referred to
+ Don't use ownership pointers unless you change ownership
+ *The following code :joy:*
```cpp
void f(X *);
void g(shared_ptr<X>);
unique_ptr<X> h(unique_ptr<X>);

void use() {
	auto p = make_shared<X>{};
	f(p.get());
	g(p);
	auto q = h(make_unique<X>(p.get()));
	q.release();
}
```

### Rules, standards, and libraries
+ Could the GSL be part of the standard?
	+ Maybe
	+ The GSL is tiny and written in portable C++11
	+ The GSL does not depend on other libraries
	+ The GSL is similar to, but not identical to `boost::` and `experimental::` component


 ### The basic C++ model is now complete
 + C++ (using the guidelines) is type safe and resource safe
	 + Which other language can claim that?
	 + Have concepts
	 + Eliminate dangling pointers
	 + Eliminate resources leaks
	 + Check for range errors
	 + Check for `nullptr`

### Question: *After 57:00*