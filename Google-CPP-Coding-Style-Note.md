#### refer to [Goolge C++ Coding Style](https://zh-google-styleguide.readthedocs.io/en/latest/google-cpp-styleguide/) for detial.
## 头文件
### Self Contained
 + 头文件自给自足（可以作为第一个头文件引入）
 + 不允许分离出`-inl.h`
### 前置声明
 + 尽可能地避免使用前置声明。使用`#include`包含需要的头文件即可
### 内敛函数
 + 函数少于等于10行
 + 谨慎对待析构函数, 析构函数往往比其表面看起来要更长, 因为有隐含的成员和基类析构函数被调用!
 + 尽量不要内联那些包含循环或`switch`语句的函数
 + **虚函数**和递归函数就不会被正常内联. 通常, 递归函数不应该声明成内联函数 
### `#include`路径及顺序
 + 相关头文件,`C`库,`C++`库, 其他库的`.h`,本项目内的`.h`
 + 按字母顺序分别对每种类型的头文件进行二次排序 

## 作用域
### 命名空间
 + 鼓励在`.cc`文件内使用匿名命名空间或`static`声明
 + 禁止使用 using 指示（using-directive）
 + 禁止使用内联命名空间（inline namespace）