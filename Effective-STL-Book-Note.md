# 第1章 容器
### 2. 不要试图编写独立于容器类型的代码
+ 考虑到有时候不可避免的要从一种容器类型转换到另一种，你可以使用常规的方式来实现这种转变:使用封装技术。最简单的方式是通过对容器类型和其迭代器类型使用类型定义(`typedef`)
```cpp
class Widget {};
vector<Widget> vw;
Widget bestWidget;
vector<Widget>::iterator i = find(vw.begin(), vw.end(), bestWidget);
// 换成如下写法
class Widget {};
typedef vector<Widget> WidgetContainer;
typedef WidgetContainer::iterator WCIterator;
WidgetContainer cw;
Widget bestWidget;
WCIterator it = find(cw.begin(), cw.end(), bestWidget);
```

### 3: 确保容器中的对象副本正确而高效
+ 进去的是副本，出来的也是副本(copy in, copy out)，这是STL的工作方式
+ "剥离"问题意味着向基类对象的容器插入派生类对象几乎总是错误的
+ 是复制动作高效、正确，并防止剥离问题发生的一个简单办法是使容器包含指针而不是对象,但是指针的容器也有令人头疼的与STL相关的问题，这个时候**smart pointer**是一个很好的选择
```cpp
// instead of
Widget w[maxNumWidgets]; // 会立即创建出maxNumWidgets个Widget对象
// use
vector<Widget> w;
w.reserve(maxNumWidgets);
```

### 4: 调用empty而不是检查size()是否为0
+ `empty`对所有的标准容器都是常数时间操作,而对一些`list`实现,`size`耗费线性时间,`list`之所以这么讨厌，是因为`list`所独有的常数时间链接(`splice`)操作,由于`splice`操作是常数时间，`size`就要做出妥协，变为线性时间，如下:
```
list<int> list1;
list<int> list2;
list1.splice(
    list1.end(), list2,
    find(list2.begin(), list2.end(), 5),
    find(list2.rbegin(), list2,rend(), 10).base()
);
```

### 5: 区间成员函数优先于与之对应的单元素成员函数
+ 使v1的内容和v2的后半部分相同的最简单操作是:
```cpp
v1.assign(v2.begin() + v2.size() / 2, v2.end())
```
+ 几乎所有通过利用插入迭代器(`insert_iterator`)的方式(即利用`inserter`、`back_inserter`或`front_insert`)来限定目标的`copy`调用,其实都可以被替换为对区间成员函数`insert`的调用

```cpp
v1.clear();
copy(v2.begin() + v2.size() / 2, v2.end(), back_inserter(v1));
// 可以替换为
v1.insert(v1.end(), v2.begin() + v2.size() / 2, v2.end());
```

### 6: 当心C++编译器最烦人的分析机制
+ 假设有一个存有整数的文件，想把这些整数复制到一个list中，考虑以下代码:
```cpp
ifstream dataFile("ints.dat");
list<int> data(istream_iterator<int>(dataFile),
               istream_iterator<int>());
```
+ 编译器会认为以上代码只是声明了一个函数,因为C++编译器的一条普遍规律是，尽可能地解释为函数声明,有两种方法:
```cpp
list<int> data((istream_iterator<int>(dataFile)),
               istream_iterator<int>());
//更好的方法是在对data的声明中避免使用匿名的istream_iterator对象(尽管使用匿名对象是一种趋势，但此处为了工作正常，是需要付出点代价的)
ifstream dataFile("inits.data");
istream_iterator<int> dataBegin(dataFile);
istream_iterator<int> dataEnd;
list<int> data(dataBegin, dataEnd);
```

### 7: 如果容器中包含了通过new操作创建的指针,切记在容器对象析构前将指针delete掉
```cpp
void doSomething() {
    vector<Widget*> vwp;
    for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
        vwp.push_back(new Widget);
    // 这里发生了Widget泄露
}
```
+ 第一种解决方式
```cpp
template<typename T>
struct DeleteObject: public unary_function<const T*, void> {
    void operator()(const T* ptr) const {
        delete ptr;
    }
};
void doSomething() {
    // ...
    for_each(vwp.begin(), vwp.end(), DeleteObject<Widget>());
}
```

+ 进一步改善
```cpp
struct DeleteObject {
    template<typename T>
    void operator()(const T* ptr) const {
        delete ptr;
    }
};
void doSomething() {
    deque<SpecialString*> dssp;
    for_each(dssp.begin(), dssp.end(), DeleteObject());
}
```

+ 以上方式如果在for_each调用前发生异常，仍然发生资源泄露,进一步改善依赖智能指针
```cpp
void doSomething() {
    typedef boost::shared_ptr<Widget> SPW;
    vector<SPW> vwp;
    for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
        vwp.push_back(SPW(new Widget));
}
```

### 8. 切勿创建包含`auto_ptr`的容器
+ `auto_ptr`的容器是被禁止的，试图使用它们的代码不会被编译通过
+ 原因是当你复制一个`auto_ptr`时，它所指向的对象的所有权被移交到拷入的`auto_ptr`上，而它自身被置为`NULL`
```cpp
auto_ptr<Widget> pw1(new Widget);
auto_ptr<Widget> pw2(pw1); // pw2指向pw1的Widget,pw1被置为NULL
```

### 9. 慎重选择删除元素的方法(*网易游戏面试题*)
+ 要删除容器中有特定值的所有对象:
    + 容器是`vector,string,deque`,则使用`erase-remove`
    ```cpp
    vector<int> c;
    c.erase(remove(c.begin(), c.end(), 1963), c.end());
    ```
    + 容器是`list`,则使用`remove`
    ```cpp
    list<int> c;
    c.erase(1963);
    ```
    + 容器是关联容器(`set/multiset/map/multimap`),使用`erase`成员函数
    ```cpp
    set<int> c;
    c.erase(1963); 
    ```
+ 要删除容器中满足特定判别式（条件）的所有对象
    + 容器是`vector, string, deque`,则使用`erase-remove_if`
    ```cpp
    bool badValue(int x);
    c.erase(remove_if(c.begin(), c.end(), badValue),        c.end());
    ```
    + 容器是`list`,用`remove_if`
    ```cpp
    c.remove_if(badValue); 
    ```
    + 容器是标准关联容器,使用`remove_copy_if和swap`,或者写一个循环来遍历容器中的元素，记住当把迭代器传给`erase`时，要对它*后缀递增*
    ```cpp
    // first way
    AssocContainer<int> c;
    AssocContainer<int> goodValues;
    remove_copy_if(c.begin(), c.end(),
                    inserter(goodValues,
                             goodValues.end()),
                             badValue);
    c.swap(goodValues);

    // second way
    AssocContainer<int> c;
    for (AssocContainer<int>::iterator i = c.begin();
        i != c.end();) {
        if (badValue(*i)) c.erase(i++);
        else ++i;
    }
    ```
+ 要在循环内部做某些（除了删除对象之外的）操作
    + 标准序列容器,则写一个循环来遍历容器中的元素，记住每次调用`erase`时，要用它的返回值更新迭代器
    ```cpp
    for (SeqContainer<int>::iterator i = c.begin();
        i != c.end();) {
        if (badValue(*i)) {
            logFile << "Erasing" << *i << "\n";
            i = c.erase(i);
        } else ++i;
    }
    ```
    + 标准关联容器，则写一个循环来遍历容器中的元素，记住当把迭代器传给`erase`时，要对迭代器做后缀递增
    ```cpp
    ofstream logFile;
    AssocContainer<int> c;
    for (AssocContainer<int>::iterator i = c.begin();
        i != c.end();) {
        if (badValue(*i)) {
            logFile << "Erase"  << *i << "\n";
            c.erase(i++);
        }
        else ++i;
    }
    ```