### Make simple tasks simple###
+ Uniform and universal initialization
+ Auto
+ Range-for
+ User-defined literals
+ Constexpr


### Uniform initialization ### *VS2012 doesn't support*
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

### auto ### *VS2012 support*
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

### range-for ### *VS2012 support*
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
### User-Defined Literals ###  *VS2012 doesn't support*
+ Examples
```cpp
"Hello"		//const char*
"Hello"s	//std::string
2.3*5.3i	//"i" for "imaginary": a complex number
4h+6min+3s 	//4 hours, 6 minutes, 3 seconds
```
+ Can be used for **type-rich programming** *To Delve into*
```cpp
Speed s = 100m / 9s;
Acceleration a1 = s / 9s;
Acceleration a2 = s;			//error : unit mismatch
```
+ Definition
```cpp
complex<double> operator"" i(long double d) { return {0,d}; }
```

###  General constant expressions ### *VS2012 doesn't support*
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
 
