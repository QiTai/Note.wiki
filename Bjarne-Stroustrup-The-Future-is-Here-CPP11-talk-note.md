### Make simple tasks simple###
+ Uniform and universal initialization
+ Auto
+ Range-for
+ User-defined literals
+ Constexpr


### User-Defined Literals ###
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

###  General constant expressions ###
+ Think
	* ROM
	* concurrency
	* Compile-time computation (performance, compactness) 
	* Type safety(reliability, maintainability)
