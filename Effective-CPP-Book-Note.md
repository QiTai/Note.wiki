#Note


### Item 6: Explicitly disallow the use of compiler-generated functions you don't want. ###
  +  将相应的成员函数声明为`private`,并且不予实现
  +   使用像Uncopyable这样的基类，如下
```C++
class Uncopyable {
protected:
	Uncopyable() { }
	~Uncopyable() { }
private:
	Uncopyable(const Uncopyable&);
	Uncopyable& operator=(const Uncopyable&);
};

class HomeForSale: private Uncopyable {

};
```



### Item 13: Use objects to manage resources. ###
 + 把资源放进对象内，依赖C++的“析构函数自动调用机制”确保资源被释放。
 + C++11中智能指针`auto_ptr`和`shared_ptr`.  
```cpp
#include <memory>
void f() {
	std::auto_ptr<Investment> pInv(createInvestment());
}
```
 + 获得资源后立刻放进管理对象(RAII)(Resource Acquisition is Initialization)(资源取得时机便是初始化时机)
 + 但是不能让多个`auto_ptr`指向同一对象，若通过copy构造函数或copy assignment操作符复制它们，原来`auto_ptr`会指向`NULL`,而复制的指针将取得资源唯一拥有权
```cpp
std::auto_ptr<Investment> pInv2(pInv); //此时pInv2指向对象，而pInv1为NULL
pInv1 = pInv2;						   //此时pInv1指向对象，而pInv2为NULL
```
 + 但是STL容器要求其元素具有“正常”的复制行为，所以引入`shared_ptr`.
```cpp
void f() {
	std::shared_ptr<Investment> pInv(createInvestment());
	std::shared_ptr<Investment> pInv2(pInv1);  //pInv1和pInv2指向同一个对象
	pInv1 = pInv2;  //无变化
}					//pInv1和pInv2被销毁，所指向的对象也自动销毁		
```
+ `auto_ptr`和`shared_ptr`两者在其析构函数做`delete`而不是`delete[]`,所以不要让它们管理动态分配的`array`.
```cpp
std::auto_ptr<std::string> aps(new std::string[10]);	//wrong usage;
std::shared_ptr<int> spi(new int[1024]);				//wrong usage;
```
+ 在c++11中，并没有特别针对“C++动态分配数组”而设计的智能指针，因为`vector`和`string`几乎总是可以取代动态分配.如果一定想用，参考`boost::scoped_array`和`boost::shared_array`.


### Item 17: Store newd objects in smart pointers in standalone statements. ###
```cpp
int priority();
void processWidget(std::tr1::shared_ptr<Widget> pw, int priority);

//以下调用方式仍然可能会导致内存泄露
processWidget(std::tr1::shared_ptr<Widget>(new Widget), priority());
//不同与Java和C#,总是以特定次序完成函数参数的计算，c++编译器以怎样的方式完成函数参数的计算弹性是很大的。

//避免这类问题，以独立语句将newd对象置于智能指针中
std::tr1::shared_ptr<Widget> pw(new Widget);
processWidget(pw, priority());

// runnable src demo
#include <memory>
#include <string>
#include <iostream>

using std::endl;
using std::cout;
using std::string;

class Widget {
    public:
        Widget(string name) : _name(name) {    }
        string getName() const { return _name; }
    private:
        string _name;
};

int priority() {
    return 2;
}

void processWidget(std::shared_ptr<Widget> pw, int priority) {
    cout << pw->getName() << endl;
}

int main() {
    std::shared_ptr<Widget> pw (new Widget("hello, shared_ptr!") );
    processWidget(pw, priority());
}

```
 + run it with -std=c++0x and get screen output "hello, shared_ptr!"


### Item 14: Think carefully about copying behavior in resource-managing classes ###
+ 对于非heap-based资源，就要建立自己的资源管理类
```cpp
void lock(Mutex* pm);
void unlock(Mutex* pm);
```
+ 为了确保不会忘记将一个锁住的Mutex解锁，建立一个类来管理锁
```cpp
class Lock {
public:
	explicit Lock(Mutex* pm) 
		: mutexPtr(pm) {
		lock(mutexPtr);
	}
	~Lock() {
		unlock(mutexPtr);
	}
private:
	Mutex* mutexPtr;
}
```
+ 以上已经符合RAII方式，但是如果Lock对象被复制，怎么办?
```cpp
Lock ml1(&m);
Lock ml2(ml1);
```
+ **禁止复制** _Refer to Item 6 for detail_
+ **对底层资源用“引用计数法"**,通常只要内含`std::shared_ptr`变量，RAII classes便可实现出reference-counting copying行为。但是`std::shared_ptr` 缺省行为是"引用次数为0时删除其所指物",但对于Mutex，我们只需要释放锁。
+ 幸运的是，`std::shared_ptr`允许制定"删除器"
```cpp
class Lock {
public:
	explicit Lock(Mutex* pm)
		: mutexPtr(pm, unlock) {         //unlock即为之前定义的释放锁函数
			lock(mutexPtr.get());
		}
private:
	std::shared_ptr<Mutex> mutexPtr;
};
```
+ 复制底部资源
+ 转移底部资源的拥有权，比如`auto_ptr` 奉行的宗旨


### Item15: Provide access to raw resources in resources-managing classes###
+ 资源管理类很棒，但是很多API需要直接访问原始资源，如下
```cpp
int daysHeld(const Investment* pi);
std::shared_ptr<Investment> pInv(createInvestment());
int days = daysHeld(pInv); 			// wrong usage!
```
+ 需要一个函数将RAII class对象(此例中的`std::shared_ptr` 转换为其所内含的原始资源，两种方法：
**显示转换**和**隐式转换**
+ `std::shared_ptr`和`std::auto_ptr`都提供了get成员函数，用以显式转换
```cpp
int days = daysHeld(pInv.get());
```
+ 几乎所有智能指针，包括`std::shared_ptr`和`std::auto_ptr`重载了指针取值操作符(`operator->`和`operator*`，允许隐式转换至底部原始指针
```cpp
class Investment {
public:
	bool isTaxFree() const;
	...
};
Investment* createInvestment();
std::shared_ptr<Investment> pi1(creatInvestment());
bool taxable1 = !(pi1->isTaxFree());	//经由operator->访问资源
std::auto_ptr<Investment> pi2(createInvestment());
bool taxable2 = !((*pi2).isTaxFree());  //经由operator*访问资源
```

+ RAII class example II
```cpp
FontHandle getFont();
void releaseFont(FontHandle fh);
class Font {
public:
	explicit Font(FontHandle fh)
		: f(fh) { }
	~Font() { releaseFont(f); }
private:
	FontHandle f;
};
```
+ 显示转换函数
```cpp
class Font {
public:
	FontHandle get() const { return f; }
};
```
+ 用法
```cpp
void changeFontSize(FontHandle f, int newSize); //C API
Font f(getFont());
int newFontSize;
changeFontSize(f.get(), newFontSize);
```
+ 隐式转换函数
```cpp
class Font {
public:
	operator FontHandle() const { return f; } //隐式转换函数
};
```
+ 用法
```cpp
Font f(getFont());
int newFontSize;
changeFontSize(f, newFontSize);
```

+ 一般而言，**显示转换比较安全**，推荐使用显示转换

### Item16: Use the same form in corresponding uses of new and delete###
+ C++标准库含有的`string`和`vector`等`template`,可将数组的需求降至几乎为0
+ `new`中用`[]`,则`delete`中也要用`[]`

### Item35: Consider alternatives to virtual functions
+ **目标：**不同人物以不同的方式来计算健康指数
+ 最传统的方法
```cpp
class GameCharacter {
public:
	virtual int healthValue() const;
};
```
+ 藉由Non-Virtual Interface手法实现**Template Method**模式
	+ 令客户通过public non-virtual 成员函数间接调用private virtual函数，称为non-virtual interface(NVI)手法,是所谓**Template Method设计模式**的一个独特表现方式。
```cpp
class GameCharacter {
public:
	int healthValue() const {
		//...
		int retVal = doHealthValue();
		//...
		return retVal;
	}
private:
	virtual int doHealthValue() const {
		//...
	}
};
```
* 藉由Function Pointers实现**Strategy模式**
```cpp
class GameCharacter;
int defaultHealthCalc(const GameCharacter& gc);
class GameCharacter {
public:
	typedef int (*HealthCalcFunc)(const GameCharacter&);
	explicit GameCharacter(HealthCalcFunc hcf = defaltHealthCalc) :
		healthFunc(hcf) { }
	int healthValue() const { return healthFunc(*this); }
private:
	HealthCalcFunc healthFunc;
};
```
* 藉由tr1::function完成**Strategy模式**
```cpp
class GameCharacter;
int defaultHealthCalc(const GameCharacter& gc);
class GameCharacter {
public:
	typedef std::tr1::function<int (const GameCharacter&)> HealthClcFunc;
	explicit GameCharacter(HealthCalcFunc hcf = defaltHealthCalc) :
		healthFunc(hcf) { }
	int healthValue() const { return healthFunc(*this); }
private:
	HealthCalcFunc healthFunc;
};
```
+ 古典**Strategy模式**
```cpp
class GameCharacter;
class HealthCalcFunc {
public:
	virtual int calc(const GameCharacter& gc) const { ... }
};

HealthCalcFunc defaultHealthCalc;
class GameCharacter {
public:
	explicit GameCharacter(HealthCalcFunc& phcf = &defaultHealthCalc) :
		pHealthCalc(phcf) { }
	int healthValue() const { return pHealthCalc->calc(*this); }
private:
	HealthCalcFunc* pHealthCalc;
};
```


### Item39: Use private inheritance judiciously ###
+ 由`private base class`继承而来的所有成员，在derived class中都会变成`private`属性,所以`private`继承意味着implemented-in-terms-of而不是is-a关系
+ 尽量用复合，必要时（当要访问`protected`成员和重写`virtual`函数时)才使用`private`继承，无论什么时候，只要可以，你还是应该选择复合
```cpp
class Timer {
public:
	explicit Timer(int tickFrequency);
	virtual void onTick() const;
};
// one way 
class Widget : private Timer {
private:
	virtual void onTick() const;
}
// another way using composition
class Widget {
private:
	class WidgetTimer: public Timer {
	public:
		virtual void onTick() const;
	};
	WidgetTimer timer;
};
```