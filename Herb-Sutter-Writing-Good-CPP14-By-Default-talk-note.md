## Writing Good C++14... *By Default*

### Already Available: "Not Your Father's C++"
+ C++ 98 code
```cpp
circle* p = new circle(42);
vector<shape*> v = load_shapes();
for (vector<shape*>::iterator i = v.begin(); i != v.end(); ++i) {
	if (*i && **i = *p)
		cout << **i << "is a match" << endl;
}
// ... later, possible elsewhere
for (vector<shape*>::iterator i = v.begin(); i != v.end(); ++i) {
	delete *i;
}
delete p;
```

+ Modern C++
```cpp
auto p = make_shared<circle>(42);
auto v = load_shapes();
for (auto &s : v) {
	if (s && *s == *p)
		cout << *s << "is a match" << endl;
}
```

+ Clean: As clean and direct as any other modern language, including many of the same new features(type declaration, range-for, lambdas)
+ Safe: including exception-safe. No need for "delete", leverage automatic lifetime management.
+ Fast: As fast as ever. Sometimes faster(e.g. thanks to move semantics, constexpr)

### Type safety overview
+ GSL Types
	+ `byte`: Raw memory, *not* char
	+ `variant<...Ts>`: contains one object at a time ("tagged union")
+ Rules:
	+ Don't use `reinterpret_cast`
	+ Don't use `statci_cast` downcasts. Use `dynamic_cast` instead.
	+ Don't use `const_cast` to cast away `const`
	+ Don't use C-style (T) expression casts that would perform a `reinterpret_cast, static_cast, dynamic_cast, or const_cast`
	+ Don't use a local variable before it has been initialized.
	+ Always initialize a member variable
	+ Avoid accessing members of raw unions. Prefer variant instead.
	+ Avoid reading from varargs or passing vararg arguments. **Prefer variadic template parameters instead.**:joy:(*to delve*)

### Bounds safety overview
+ GSL types
	+ `array_view<T, Extents>`: A view of contiguous T objects, **replaces (*, len)**
	+ `string_view<CharT, Extent>`: Convenience alias for a 1-D `array_view`
	+ Note: `array_view` and `not_null` are the **only GSL type** with any run-time work
+ Rules
	+ Don't use pointer arithmetic. Use array_view instead;
	+ Only index into arrays using constant expressions.
	+ Don't use array-to-pointer decay.
	+ Don't use std::functions and types that are not bounds-checked.

### Using types in/with old code
+ New types interoperate cleanly with existing code, so you adopt them incrementally,.
```cpp
std::vector<int>& vec; f(vec);       |--     
int* p; size_t len;    f({p, len});  |--  -->void f(array_view<int> av);
std::array<int>& arr;  f(arr);       |--  
```

+ before
```cpp
void f(_In_reads_(num) Thing* things, unsigned count) {
	unsigned totalSize = 0;
	for (unsigned i = 0; i <= count; ++i)
		totalSize += things[i].GetSize();
	memcpy(dest, things, count);
}
void caller() {
	Thing things[10];  //uninitialized data
	f(things, 5);
	f(things, 30);     //wrong size
```
+ after *don't run because doesn't have array_view:joy:*
```cpp
void f(array_view<const Thing> things) {
	unsigned totalSize = 0;
	for (auto& thing : things)
		totalSize += thing.GetSize();
	copy(things, dest); 	//std::copy(range)
}
void caller() {
	Thing things[10];    //unitialized data
	f(things);           //length ok & uninit compile err
	f({things, 5});      //ok, and convenient: add{}
	f({things, 10});     //compile-time error
```


### Lifetime safety overview
+ GSL types, aliases, concept
	+ Indirection concept:
		+ Owner (can't dangle): `owner<>, containers, smart pointers,...`
		+ Pointer(could dangle): *, &, iterators, array_view/string_view, ranges
		+ `not_null<T>`: Wraps any Indirection and enforces non-null
	+ `owner<>`: Alias, ABI-compatible, building block for smart ptrs, containers
		+ Mainly `owner<T*>`
+ Rules
	+ Prefer to allocate heap objects using **make_unique/make_shared or containers**;
	+ Otherwise, use `owner<>` for source/layout compatibility with old code. Each non-null `owner<>` must be deleted exactly once, or moved.
	+ Never dereference a null or invalid Pointer.
	+ Never allow an invalid Pointer to escape a function.


### Principles
+ Pointer parameters are valid for the function call & independent by default
	+ Enforced in the caller: Prevent passing a Pointer the callee could invalidate
+ A Pointer returned from a function is derived from its inputs by default
	+ Enforced in the callee


### About unique_ptr 
```cpp
unique_ptr<A> myFunc() {
	unique_ptr<A> pa(new A());
	return pa;
}
const A& rA = *myFunc();
use(rA);
```
+ This way of coding would not report error by VS2012 and VS2015, but rA will not get as what we want. And What Herb Sutter shows is making the compiler report error when we assign a temporary variable to rA.

+ right way *tested by me*
```cpp
unique_ptr<A> myFunc() {
	unique_ptr<A> pa(new A());
	return pa;
}
auto p = myFunc();
const A& rA = *p;
use(rA);
```
+ another good way *tested by me*
```cpp
unique_ptr<A> myFunc() {
	unique_ptr<A> pa(new A());
	return pa;
}
const auto& rA = myFunc();
use(*rA);
```

### Calling Functions: Parameter lifetimes
+ In callee, assume Pointer params are valid for the call, and independent
+ In caller, enfore no arguments that we know the callee can invalidate
+ The following code : will be OK in VS2012 and VS2015, but Sutter want the compiler to point the error, because Sutter wants us to write good C++14 by default!
```cpp
void f(int*);
void g(shared_ptr<int>&, int*);
shared_ptr<int> gsp = make_shared<int>();
int main() {
	f(gsp.get());       // error, arg points to gsp', and gsp is modifiable by f
	auto sp = gsp;
	f(sp.get());        // ok, arg points to sp', and sp is not modifiable by f??
	g(sp, sp.get());    // error, arg2 points to sp', and sp is modifiable by f
	g(gsp, sp.get());   // ok, arg2 points to sp', and sp is not modifiable by f??
```

### Que
+ Why would we need a array_view  when we could use vector to replace where array appears?
