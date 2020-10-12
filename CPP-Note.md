# Note
### const auto* vs. const auto
+ http://www.nuonsoft.com/blog/2018/07/06/const-auto-versus-const-auto-for-pointer-types/

### 两个vector可以比较大小，按照函数lexicographical_compare来比较
```cpp
vector<int> a{1, 2, 3};
vector<int> b{1, 3, 2};
vector<int> c{9, 9};
auto res = max(a, b); // res = {1, 3, 2};
res = max(a, c); // res = {9, 9};
auto res2 = lexicographical_compare(a.begin(), a.end(), b.begin(), b.end()); // res2 = true;
auto res3 = lexicographical_compare(a.begin(), a.end(), c.begin(), c.end()); // res3 = true;
```

### [Google C++ Code Style](https://zh-google-styleguide.readthedocs.io/en/latest/google-cpp-styleguide/)
### C++11 [右值引用与转移语义](https://www.ibm.com/developerworks/cn/aix/library/1307_lisl_c11/index.html)
### C++11 allows in-class initialization of non-static and non-const members!
+ Before C++11, we could only perform in-class initialization on static const members of integral or enumeration type.

### auto&& vs. auto& vs. const auto& vs. const auto&& vs. auto

###  std::map<> vs. std::unoreder_map<>
+ It's largely a historical accident. The standard containers (along with iterators and algorithms) were one of the very last additions before the feature set of the standard was frozen. As it happened, they didn't have what they considered an adequate definition of a hash-based map at the time, and there wasn't time to add it before features were frozen, so the original specification included only a tree-based map.
+ C++ 11 added std::unordered_map (as well as std::unordered_set and multi versions of both), which is based on hashing though.

### C++中构造函数可以是虚函数嘛？
+ 不可以，因为虚函数需要虚函数表，如果构造函数都是虚函数的话，而虚函数表在构造之前是不存在的，所以不能构造函数不能是虚函数。

### Why C++虚析构函数?
+ 当derived class对象经由一个base class指针被删除时，而该base class带着一个non-virtual析构函数，其对象的derived成分没被销毁
+ refer to Effective C++

### B继承A1和A2,那么`A1 *a = & b; (b is an instance of B), a->A2_property`是如何取到内存中b对象中的A2_property属性，因为此时a的地址是指向b对象的起始地址。
+ 答案：对象b中会存有各个基类对象属性的偏移地址，然后通过这个偏移地址来拿到基类的属性

### C++对象内存分配(考虑虚函数，虚继承)
+ 个人总结：
  + 当一个对象调用虚函数，实际调用过程：找到对象vptr指向的vtbl，然后在vtbl中寻找合适的函数指针,由于父类和子类的vtbl不同，所以调用的函数不同
  + VTABLE是该类的所有对象共有的，在定义该类时被初始化；而VPTR则是每个类对象都有独立一份的，且在该类对象被构造时被初始化
+ [C++对象内存模型](http://www.cnblogs.com/kekec/archive/2013/01/27/2822872.html)
+ [C++中虚函数工作原理和(虚)继承类的内存占用大小计算](http://blog.csdn.net/hackbuteer1/article/details/7883531)
+ [2013亚马逊面试题--虚继承的内存模型分析](http://blog.csdn.net/wangqiulin123456/article/details/8059536)

### Miscellany
+ exception

> If a function throws an exception not listed in its exception specification, the function unexpected(), defined in the C++ standard library, is invoked. The default behavior of unexpected() is to call terminate(). (In some situations, it may be necessary to override the actions performed by unexpected(). The C++ standard library provides a mechanism to override the default behavior of unexpected(). [STROUSTRUP97] discusses this in more detail.)

+ iomanip
```cpp
#inlcude <iomanip>
int main() {
    int n;
	std::cin >> n;								// INPUT 21
	std::cout << n << ' '						// PRINT 21
		<< std::hex << n << ' '					// PRINT 15
		<< std::dec << n << ' '					// PRINT 21
		<< std::oct << n << ' '					// PRINT 25
		<< std::setbase(10) << n << std::endl;	// PRINT 21
    return 0;
}
```
+ namespace
```cpp
namespace { static int n; }

namespace A {
	namespace { static int n; }
}
using namespace A;

int main() {
	::n = 5;	// ERROR
	n = 5;		// ERROR

	return 0;
}
```

+  the compator's difference in sort and priority_queue

```cpp
sort(nums.begin(), nums.end(), less<int>)= sort(nums.begin(), nums.ends()) : sort the array low -> high
priority_queue<int, vector<int>, less<int>) = priority_queue<int>: produce a max heap;
priority_queue<int, vector<int>, greater<int>): produce a min heap;
```

+ sort on array
```cpp
    int a[] = { 4, 5, 2, 10, 9 };
	std::sort(a, a + 5);
	std::copy(a, a + 5, std::ostream_iterator<int>(std::cout, " ")); // PRINT 2 4 5 9 10
```
+ const 
```cpp
    int a = 2;
	int b = 3;
	const int *p(&a);
	p = &b;					// OK
	//*p = b;				// ERROR
	
	int *const p2(&a);
	*p2 = b;				// OK
	//p2 = &b;				// ERROR

	const int *const p3(&a);
	//p3 = &b;				// ERROR
	//*p3 = &b;				// ERROR
```
+ [reverse_iterator::base()](http://stackoverflow.com/questions/16609041/c-stl-what-does-base-do)
```cpp
    std::vector<int> myvector;
	for (int i = 0; i<10; i++) myvector.push_back(i);

	typedef std::vector<int>::iterator iter_type;

	std::reverse_iterator<iter_type> rev_end(myvector.begin());
	std::reverse_iterator<iter_type> rev_begin(myvector.end());

	for (iter_type it = rev_end.base(); it != rev_begin.base(); ++it)
		std::cout << ' ' << *it;
	std::cout << '\n';
	std::cout << "==========================" << std::endl;
	// PRINT  0 1 2 3 4 5 6 7 8 9

	for (std::reverse_iterator<iter_type> it = myvector.rbegin(); it != myvector.rend(); it++) // mind : it++ not it--
		std::cout << ' ' << *it;
	std::cout << '\n';
	// PRINT  9 8 7 6 5 4 3 2 1 0

	std::cout << "==========================" << std::endl;
	std::vector<int> v1{ 0, 1, 2, 3, 4 };
	auto i = find(begin(v1), end(v1), 2);

	std::cout << *i << std::endl;						// PRINT 2

	std::reverse_iterator<decltype(i)> ri(i); 
	std::cout << *ri << std::endl;						// PRINT 1
	std::cout << *(ri.base()) << std::endl;				// PRINT 2

	auto j = v1.begin();
	std::reverse_iterator<decltype(j)> rj(j);
	//std::cout << *rj << std::endl;					// ERROR
	std::cout << *(rj.base()) << std::endl;				// PRINT 0

	std::cout << "==========================" << std::endl;

	std::vector<int> v;
	for (int i = 0; i < 5; i++) {
		v.push_back(i);
	}
	std::cout << *(std::find(v.rbegin(), v.rend(), 2)) << std::endl;                // PRINT 2
	std::cout << *(std::find(v.rbegin(), v.rend(), 2).base()) << std::endl;;		// PRINT 3
	v.erase(std::find(v.rbegin(), v.rend(), 2).base());
	std::copy(v.begin(), v.end(), std::ostream_iterator<int>(std::cout, " "));		// PRINT 0 1 2 4
	std::cout << std::endl;
	std::cout << *(std::find(v.rbegin(), v.rend(), 1)) << std::endl;				// PRINT 1
	cout << *(std::find(v.rbegin(), v.rend(), 1).base()) << endl;					// PRINT 2
	v.insert(std::find(v.rbegin(), v.rend(), 1).base(), 10);
	std::copy(v.begin(), v.end(), std::ostream_iterator<int>(std::cout, " "));		// PRINT 0 1 10 2 4
	std::cout << std::endl;
```
+ [STL Algorithm](http://en.cppreference.com/w/cpp/algorithm)
+ [functional](http://www.cplusplus.com/reference/functional/)
+ [How to choose between map and unordered_map?](http://stackoverflow.com/questions/13799593/how-to-choose-between-map-and-unordered-map)
+ derived class重新定义继承而来的private virtual函数，参考Herb Sutter [virtuality](http://www.gotw.ca/publications/mill18.htm)
+ 对父类的同名函数的访问：
  * base class name::访问基类同名函数或属性（*而Java中可以用super,C#中可以用base*）
+ 继承:
  * 实现机理：内存中包含了父类的所有内容（*除了虚函数*）
+ C++空类中自动创建的函数：
  * 缺省构造函数、拷贝构造函数、赋值运算符、析构函数、取址运算符
+ default constructor: consts and references must be initialized, so a class including them cannot be default-constructed unless explicitly supply constructor.

  ```C++
  struct X {
    const int a;
    const int& r;
  }
  X x; //error
  ```
+ An classical bug related to operato= returing object rather than reference
```C++
#include <iostream>
#include <vector>

using std::cout;
using std::endl;

class B {
public:
	B() { _array_ptr = NULL; }
	B(int h) {
		_h = h; 
		_array_ptr = new int[h]; 
		memset(_array_ptr, 111, _h * sizeof(int));
	}
	B(const B& rhs) : _h(rhs._h) {
		// error : because here _array_ptr may be any value that's originally in memory (not equal NULL), but this does not mean _array_ptr has been allocated memory!
		// so when use memcpy to a non-allocated _array_ptr, there will be errors;
		if (_array_ptr == NULL)
			_array_ptr = new int[rhs._h];
		else
			cout << _array_ptr << endl;
		memcpy(_array_ptr, rhs._array_ptr, _h * sizeof(int));
	}
	B operator=(const B& rhs) {
		_h = rhs._h;
		if (_array_ptr == NULL)
			_array_ptr = new int[_h];
		memcpy(_array_ptr, rhs._array_ptr, _h * sizeof(int));
		return *this;
	}
	~B() { 
		if (_array_ptr != NULL) 
			delete[] _array_ptr; 
	}

private:
	int _h;
	int *_array_ptr;
};
class A {
public:
	A(int a) {
		B tmp(3);
		b = tmp;
	}
private:
	B b;
	int _a;
};

int main() {
	A a(5);
	return 0;
}
```

+ Move Semantics
*    [C++11 Tutorial: Introducing the Move Constructor and the Move Assignment Operator](http://blog.smartbear.com/c-plus-plus/c11-tutorial-introducing-the-move-constructor-and-the-move-assignment-operator/)

*    [Move semantics and rvalue references in C++11](http://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)*这篇文章写的很好*
     + 从函数中返回的值变量可以赋给const reference,但是不能赋给refrenece
       ```cpp
       string getName() {
          return "Alex";
       }

       int main() {
          const string& name = getName(); // OK
          string & name = getName();      // Not OK
             
         const string&& name = getName(); //OK
         string&& name = getName(); //also OK
       }
       ```
     + Move constructor and move assignment operator
     ```cpp
     class ArrayWrapper {
     	public:
       		//move constructor
           ArrayWrapper(ArraWrapper && other)
           	: _p_vals(other._p_vals)
            , _size(other.size) {
            	other._p_vals = NULL;
                other._size = 0;
            }
        private:
        	int * _p_vals;
            int _size;
     };

     	
     ```
     + **std::move** *change lvalue to rvalue, in order to call move constructor instead of copy constructor*
     ```cpp
      ArrayWrapper (ArrayWrapper &&other)
     	 : _p_vals(other._p_vals)
     	 , _metadata(std::move(other._metadata)) {
     		other._p_vals = NULL;
     	}
     ```
+ Boost Library Usage
  * VS2012
    + 下载boost包
    + 将工程属性->C/C++->常规->附加包目录中添加下载的boost包所在目录
    + 在cpp或h文件`include <boost/lexical_cast.hpp>`
  * Linux
    +   下载boost包
        + 在cpp或h文件`include <boost/lexical_cast.hpp>`
    +   在编译的时候在命令中添加`-I/home/charles/Software/boost_1_59_0/`,全部命令为
                  `g++ -o boost_practice boost_practice.cpp -I/home/charles/Software/boost_1_59_0/` 

