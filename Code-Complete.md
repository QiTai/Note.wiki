### 6 Working Classes
#### 6.1 Class Fundations: Abstraction Data Types (ADTs)
+ 不要让ADT依赖于其存储介质
+ Handling Multiple Instances of Data with ADTs in Non-Object-Oriented Environments
	+ 每次使用ADT服务子程序时都明确指明实例 CreateFont(fontId) DeleteFont(fontId) SetCurrentFont(fontId)
	+ 明确地向ADT服务子程序提供所要用到的数据，（声明Font数据类型，并把它传给ADT中每一个服务子程序）
	+ 使用隐含实例（倍加小心） SetCurrentFont(fontId)一旦设置了当前字体，其他所有服务子程序在被调用时都会使用这个当前字体，但这也意味着，你必须在用到字体操作的所有代码中跟踪当前的字体实例。
	  	



### 7 High-Quality Routines
#### 7.2 Design at the Routine Level
+ 功能内聚性(functional cohesion): 让一个子程序仅执行一项操作

#### 7.3 Good Routine Names
+ 描述子程序所做的事情：描述所有的输出结果和副作用
+ 避免使用无意义的、模糊或表达不清的动词 HandleOutput() -> FormatAndPrintOutput()
+ 变量名的最佳长度是9-15个，子程序通常比变量复杂，因此会稍微长一些
+ 给函数命名是要对返回值有所描述：比较好的例子有: cos(), customerId.next(), printer.IsReady(), pen.CurrentColor()
+ 给过程起名时使用预期强烈的动词+宾语的形式：如PrintDocument(), CalcMonthlyRevenues(), CheckOrderInfo(), RepaginateDocument()等; 在面向对象语言中，你不用在过程中加入对象的名字，因为对象本身已经包含在调用语句中了,你可以使用document.Print(), orderInfo.Check(), monthlyRevenue.Calc();
+ 准确使用对仗词

#### 7.4 How Long Can a Routine Be
+ 较好的经验: 200行以内

#### 7.5 How to Use Routine Parameters
+ 按照输入-修改-输出的顺序排列参数(C函数库中所有会被修改的参数都列在最前面)
+ 考虑in/out关键字,以下是一种C++的实现方式，但是并不推荐
```cpp
#define IN
#define OUT
void InvertMatrix(
	IN Matrix originalMatrix,
	OUT Matrix *resultMatrix
)

void ChangeSentenceCase(
	IN StringCase desireCase,
	IN OUT Sentence *sentenceToEdit.
)
```
+ 如果几个子程序使用了类似的参数，应该是这些参数的顺序保持一致
+ 把状态或出错变量放在最后
+ 不要把子程序的参数用作工作变量
+ 在接口中对参数的假定加以说明，一种比注释更好的方法，是在代码中使用断言(assertion)
	+ 参数的单位
	+ 如果没有使用枚举类型的话，应该说明状态代码和错误值的含义
	+ 所能接受的数值的范围
	+ 不该出现的特定数值
+ 把子程序的参数限制在大约7个以内
+ 考虑对参数采用某种标示输入、修改、输出的命名规则，如i_,m_,o_或者Input_, Modify_, Output_
+ 为子程序传递泳衣维持其接口抽象的变量或对象

#### 7.7 Macro Routine and Inline Routines
+ 把宏表达式整个包含在括号里
```cpp
#define Cube(a) ((a) * (a) * (a))
```
+ 把含有多条语句的宏用大括号括起来(用宏替代函数是很糟糕的编程，不要使用)
```cpp
#define LookupEntry(key, index) { \
	index = (key - 10) / 5; \
	index = min(index, MAX_INDEX); \
	index = max(index, MIN_INDEX); \
}
```
+ Limitations on the Use of Macro Routines
	+ C++取代宏的方案
		+ const代替常量
		+ inline可以定义可被编译为内嵌的代码函数
		+ template可以以类型安全的方式定义标准操作min/max
		+ enum可以定义枚举类型
		+ typedef可以定义简单的类型替换
+ Inline routines
	+ 节制使用inline子程序：违反了封装原则，因为C++要求程序员把inline子程序的实现代码写在头文件中


### 11 The Power of Variable Names
#### 11.1 Considerations in Choosing Good Names
+ 以问题为导向，一个好记的名字反应的是问题(what)，而不是解决方案(how)
+ Optimum Name Length: 10-16个字符
+ 对位于全局命名空间中的名字加以限定词
+ Computed-Value Qualifiers in Variable Names: 变量中的计算值限定词如total, sum, max, min, average, record, string, pointer等，这样的限定词用来修饰名字时，记住将限定词放在**名字的最后**。如：revenueTotal, expenseAverage

#### 11.2 Naming Specific Types of Data
+ Naming Loop Indexes: 如果循环很短，可以使用i,j,k. 但是如果存在循环嵌套，就应该给循环变量赋予更长的名字以提高可读性；
```java
for (teamIndex = 0; teamIndex < teamCount; teamIndex++) {
	for (eventIndex = 0; eventIndex < eventCount[teamIndex]; eventIndex++) {
		score[teamIndex][eventIndex] = 0;
	}
}
```
+ Naming Status Variables: 为状态变量取一个比flag更好的名字，尽量避flag, statusflag之类的名字（过了一段时间基本上也就记不得这是什么状态），而应该取dataReady, charaterType, reportType, recalcNeeded之类一看就知道状态含义的名字。
+ Naming for Temporary Variables: 尽量减少temp,x之类的命名，相反temp变量如果有实际意义，给出实际意义的命名。
+ Naming Boolean Variables:
	+ classical boolean variables: done, error, found, success, ok;
	+ 给布尔变量赋予隐含“真/假”含义的名字，而不要取想status/sourceFile之类的糟糕的boolean变量名。
	+ 有些程序员喜欢给布尔变量名加上is,例如isdone, isFound, isError,这样会降低简单逻辑表达式的可读性，(if(isFound)不如if(found)可读性强)，所以还是推荐不要加is.

+ Naming Enumerated Types
	+ 使用枚举类型的时候，通过使用组前缀，如Color_, Planet_或者Month_来明确表示该类型的成员属于一个组

#### 11.4 Informal Naming Conventions
+ Guidelines for a language-Independent Convention
	+ 区分变量名和子程序名字：变量名和对象名以小写字母开始，*子程序名字以大写字母开始（待商榷）*
	+ 标识全局变量： 加上g_前缀
	+ 标示成员变量：加上m_前缀
	+ 标示类型声明：可以考虑加上t_前缀
	+ 标识具名常量：可以考虑加上c_前缀，但是在C++/JAVA中更多是全大写
	+ 驼峰和下划线尽量只使用一种，变量名首字母是否大写（历史之争无结果，建议小写）
+ Guidelines for language-Specific Conventions
	+ C [refer to C Programming Guidelines]
		+ 变量名和子程序全部小写
		+ 下划线做分割符
	+ C++ [The Elements of C++ Style]
		+ 类和其他类型的名字混合大小写（MixedUpperAndLowerCase()）
		+ 变量名和函数命中的第一个单词小写，后续每个单词的首字母大写
		+ 不把下划线用做名字中的分隔符，除非用于全部大写的名字及特定的前缀中（如g_,m_）
	+ Java [The Elements of Java Style]
		+ 类名和接口名灭个单词的首字母均大写，包括第一个单词
		+ 变量名和方法名中的第一个单词小写，后续每个单词的首字母大写
+ Sample Naming Conventions
	+ 变量名应该包含三种信息: 1) 变量的内容(他代表什么) 2) 数据的种类(具名变量，简单变量，用户自定义类型或类) 3) 变量作用域(私有的，类的，包的，全局变量)
	+ Details Guidelines for C/C++/Java -> Page 277

#### 11.6 Creating Short Names That Are Readable
+ General Abbreviation Guidelines
	+ 创建缩写的原则，其中一些原则彼此冲突，不要同时使用
		- 标准缩写
		- 去掉所有非前置元音 computer->cmp screen->scr integer->int
		- 去掉虚词and, or, the
		- 使用每个单词的前几个字母

#### 11.7 Kinds of Names to Avoid
+ 避免在名字中使用数字，如file1, file2,请考虑更好的选择
