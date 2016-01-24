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


### Bounds safety overview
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
+ after *don't run through in VS2012*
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
