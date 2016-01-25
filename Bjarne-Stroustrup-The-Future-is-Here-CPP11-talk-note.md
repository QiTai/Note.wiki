### Make simple tasks simple###
+ Uniform and universal initialization
+ Auto
+ Range-for
+ User-defined literals
+ Constexpr


### Uniform initialization  *VS2012 doesn't support;* *VS2015 support*
+ You can use {}-initialization for all types in all contexts
```cpp
int a[] = {1, 2, 3};
vector<int> v{1, 2, 3};
vector<string> geek_heros = {
	"Dahl", "Kernighan", "Mcllroy" };

thread t {}; //default initialization
			 //remember "thread t();" is a function declaration
complex<double> z{1, 2}; //invokes constructor
struct S {double x, y;} s {1, 2}; //no constructor(just initialize members)
```

+ {}-initialization X{v} yields the same value of x in every context
```cpp
X x{a};
X* p = new X{a};
z = X{a};			//use as const
 
void f(X);	
f({a})				//function argument (of type X)
X g() {
	//...
	return {a};     //function return value(funtion returning X)
}
Y::Y(a): X{a} {/*...*/}; //base class initializer
```

### auto  *VS2012 support*
+ Deduce a type of an object from its initializer
```cpp
auto x = 1;  	// x is an int
auto y = 1.2;   // y is a double
```
+ Most useful when types gets hard to type or hard to know
```cpp
template<class C>
void use(C& c) {
	for (auto p = c.begin(); p != c.end(); ++p)
		std::cout << *p << std::endl;
}
```
+ Curio: The oldest C++11 feature
	* I implemented it in 1983/84

### range-for  *VS2012 support*
+ Make the simplest loops simpler
```cpp
template<class C>
void use(C& c) {
	for (auto x : c)
		std::cout << x << std::endl;
}
for (auto x : {1,2,4,5})
	test(x);
```
### User-Defined Literals   *VS2012 doesn't support*
*VS2015 doesn't support either*
+ Examples
```cpp
"Hello"		//const char*
"Hello"s	//std::string
2.3*5.3i	//"i" for "imaginary": a complex number
4h+6min+3s 	//4 hours, 6 minutes, 3 seconds
```
+ Can be used for **type-rich programming** *To Delve into*:joy:
```cpp
Speed s = 100m / 9s;
Acceleration a1 = s / 9s;
Acceleration a2 = s;			//error : unit mismatch
```
+ Definition
```cpp
complex<double> operator"" i(long double d) { return {0,d}; }
```

###  General constant expressions  *VS2012 doesn't support;* *VS2015 support*
+ *To Delve into :joy:*
+ Think
	* ROM
	* concurrency
	* Compile-time computation (performance, compactness) 
	* Type safety(reliability, maintainability)
```cpp
constexpr int abs(int i) { return (0 <= i) ? i : -i; }
struct  Point {
	int x, y;
	constexpr Point(int xx, int yy) : x{xx}, y{yy} { } //"literal type"
};

constexpr Point p1{1, 2};		//must be evaluated at compile time: ok
constexpr Point p2{p1.y, abs(x)}; //ok?: is x is a constant expression?
```  

### Simplify Resource management and error handling ###
+ Resources
	* A resource is something you acquire and must release (like file handle, lock, socket, other than memory)
		* Release can (and should be implicit)
	* Never leak a resource
+ RAII
	* Simplify code structure
	* Integrate resource management and error handling
+ Move
	* Simplify interfaces
	* Dont' waste cycles

### C++ Basics ###
**value**	| `int, double, complex<double>, Date, ... `
-------	    |         -------
**handle**  | 	`vector, string, thread, Matrix, ...`

handle ---> value

+ Objects can be composed by simple concatenation:
	* Arrays
	* Classes/structs
+ If you understand **int** and **vector**, you understand C++
	* The rest is "details" (1300 pages of details)
 
 ### Resource management
 + A resource should be owned by a "handle"
	 * A "handle" should present a well-defined and useful abstraction
		 + E.g. a vector, string, file, thread
 + Use constructors and a destructor
 ```cpp
 class vector {                                                  //vectors of doubles
	 Vector(initializer_list<double>);                 //acquire memory, initialize elements
	 ~Vector();                                                   //destory elements, release memory
private:
	double* elem;                                            //pointer to elements
	size_t sz;                                                    //number of elements
 };
void fct() {
	Vector v{1, 1.654};
}
 ```
+ What about errors?
	+ A resource should have an owner
	+ Throw exception in case of failure to construct (acquire)
	+ Never throw while holding a resource **not** owned by a handle

+ For all resources
	+ Memory (done by `std::string, std::vector, std::map`)
	+ Locks(e.g. `std::unique_lock`), files(e.g. `std::fstream`), sockets, threads(e.g. `std::thread`)
```cpp
// run in VS2012
#include <mutex>
std::mutex mtx;		//a resource
int sh;				//shared data
void f() {
	std::lock_guard<std::mutex> lck {mtx};   //grab (acquire) the mutex
	sh += 1;                     //manipulate shared data
}                                //implicitly release the mutex
``` 

### Refer to [The Essence of C++ talk note](https://github.com/QiTai/Note/wiki/Bjarne-Stroustrup-The-Essence-of-CPP-talk-note) for more Resources Management Details

### RAII and Move Semantics
+ All the standard-library containers provide it
	+ `vector`
	+ `list, forward_list(singly-linked list)`
	+ `map, unordered_map(hash table)`
	+ `set, multi_set`
	+ `string`
+ So do other standard resources
	+ `thread, lock_guard`
	+ `istream, fstream`
	+ `unique_ptr, shared_ptr`

### Better Support for Generic Programming
+ Lambdas
+ Varadic templates
+ Template aliases
+ Type traits

### Lambda expression :joy:
+ A lambda expression is a use-once function object
```cpp
template<class C, class Oper>
void for_all(C& c, Oper op) {	//assume C is a container of pointers
	for (auto& x : c)
		op(*x);                 //pass op() a reference to each element pointed to  
}
void user() {
	vector<unique_ptr<Shape> > v;
	while (cin) 
		v.push_back(read_shape(cin));
	for_all(v, [](Shape& s){ s.draw(); } );
	for_all(v, [](Shape& s){ s.rotate(45); } );
```

### Varadic templates
+ Any number of arguments of any types
```cpp
template<class F, class ...Args>          //thread constructor
 explicit thread(F&& f, Args&&...args);  

void f0();
void f1(int);

thread t1{f0};
thread t2{f0, 1};	//error: too many args
thread t3{f1};		//error: too few args
thread t4{f1, 1};
```

### Template aliases
+ Notation matters
+ C++98 exposes all details when we use templates
```cpp
typename iterator_traits<For>::value_type x;
```
+ C++ 11 allows us to hide details
```cpp
//???got problems 
template<typename iter>
using Value_type<T> = typename std::iterator_traits<For>::value_type;
//...
Value_type<For> x;
```
+ Had I had an initializer, I could have used **auto**
```cpp
auto x = *p;
```

### Don't start from the bare language
+ Some standard-library components
	+ Type-safe concurrency
	+ conventional threads and locks
	+ Futures and async()
+ Regular expressions
+ Hash tables*(they weren't standard until C++11)*
+ Random numbers
+ STL
	+ Many "small" improvements
		+ New algorithms, containers, functions
		+ Move semantics

### Concurrency
+ There are many kinds
+ Stay high-level
+ Stay type-rich
+ **For a lot of people, the main advantage for C++11 is not actually any  of the language features, but  the standard library for concurrency.**

### Type-Safe Concurrency
+ C++11 offers
	+ A memory model for concurrency
	+ Support for lock-free programming
	+ type-safe programming at the threads-and-locks level
	+ One simple higher-level model (futures and async taks launching)
+ Type safety is highly important

+ threads-and-locks
	+ is an unfortunately low level of abstraction
	+ is necessary for current systems programming
		+ That's what the operating systems offer
	+ presents an abstraction of the hardware to the programmer
	+ can be the basis of other concurrency abstractions

### Thread - pass argument and result
```cpp
double* f(const vector<double>& v);
double* g(const vector<double>& v);

void user(const vector<double>& some_vec) {
	double res1, res2;
	thread t1{[&]{res1 = f(some_vec); }};   // lambda: leave result in res1
	thread t2{[&]{res2 = g(some_vec); }};
	//...
	t1.join();
	t2.join();
	cout << res1 << ' ' << res2 << endl;
```

### async() - pass argument and return result
```cpp
double* f(const vector<double>& v);
double* g(const vector<double>& v);

void user(const vector<double>& some_vec) {
	auto res1 = async([] {return f(some_vec); });
	auto res2 = async([] {return g(some_vec); });
	cout << *res1.get() << ' ' << *res2.get() << endl;

```


+ Much more elegent than the explicit thread version
	+ And most often faster
