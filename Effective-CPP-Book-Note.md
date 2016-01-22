#Note
```C++
//-----------------------------------------------------------------
//Item 6: Explicitly disallow the use of compiler-generated functions you don't want.
//Two ways: (1)将相应的成员函数声明为private,并且不予实现
//          (2)使用像Uncopyable这样的基类，如下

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

//----------------------------------------------------------------
//Item 17: Store newd objects in smart pointers in standalone statements.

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

//run it with -std=c++0x and get screen output "hello, shared_ptr!"

```
