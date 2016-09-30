[TOC]
### 6 Working Classes
#### 6.1 Class Fundations: Abstraction Data Types (ADTs)
+ 不要让ADT依赖于其存储介质
+ Handling Multiple Instances of Data with ADTs in Non-Object-Oriented Environments
	+ 每次使用ADT服务子程序时都明确指明实例 CreateFont(fontId) DeleteFont(fontId) SetCurrentFont(fontId)
	+ 明确地向ADT服务子程序提供所要用到的数据，（声明Font数据类型，并把它传给ADT中每一个服务子程序）
	+ 使用隐含实例（倍加小心） SetCurrentFont(fontId)一旦设置了当前字体，其他所有服务子程序在被调用时都会使用这个当前字体，但这也意味着，你必须在用到字体操作的所有代码中跟踪当前的字体实例。

#### 6.2 Good Class Interfaces
+ Good Abstraction
	+ 类的接口应该展现一致的抽象层次，下面是一个反例

		```cpp
		class EmplyeeCensus: public ListContainer {
		public:
			void AddEmployee(Employee employee);
			void RemoveEmployee(Employee employee);

			Employee NextItemList();   	|
			Employee FirstItem();		|--> different level compared with former two methods
			Employee LastItem();		|

		}
		// 有着一致抽象层次的类接口
		class EmployeeCensus {
		public:
			void AddEmployee(Employee employee);
			void RemoveEmployee(Employee employee);
			Employee NextEmployee();
			Employee FirstEmployee();
			Employee LastEmployee();
		private:
			ListContainer m_EmployeeList();
		}
		```

	+ 尽量让接口可编程，而不是表达语义；可编程的部分由编译器强制性的要求，而语义部分则由“本接口将会被怎样使用”的假定组成，而这些是无法通过编译器来强制实施的。语义接口应通过注释说明，但尽量少用，尽量使用Assert和其他的可编程技术实现。因为一个借口中任何无法通过编译器强制实施的部分，都有可能被误用。

+ Good Encapsulation
	+ NOTE: 设计精良的模块和设计糟糕的模块的唯一最大区别就是对其他模块隐藏本模块内部数据和其他实现细节的程度
	+ 避免把私用的实现细节放入类的接口中

		```cpp
		class Employee {
		public: 
			Employee(
				FullName name, 
				String address,
				String homePhone,
				TaxId taxIdNumber,
				JobClassification jobClass
			);
			FullName GetName() const;
			String GetAddress() const;
		private:
			String m_Name;       	|
			String m_Address;		|-->暴露了实现细节
			int m_jobClass;			|
		}
		// 隐藏类的实现细节 Effective C++
		class Employee {
		public:
			Employee( );
		private:
			EmployeeImplementation *m_implementation; |将实现隐藏在指针之后
		}
		```

	+ 避免使用友元类
	+ 不要因为一个子程序里仅使用公用子程序，就把它归入公开接口
	+ 让阅读代码比编写代码更方便
	+ 要格外警惕从语义上破坏封装性:每当你发现自己是通过查看类的内部实现来得知该如何使用这个类的时候，你就不是在针对接口编程了，而是在透过接口针对内部实现编程了，封装性就破坏了，那么抽象能力就快要遭殃了
	+ 避免过于紧密的耦合关系

#### 6.3 Design and Implementation Issues
+ Containment("has a" Relationships)
	+ 在万不得已时通过private继承来实现“有一个”的关系
	+ 警惕有超过7个数据成员的类：研究表明，人们在做其他事情时能记住的离散项目的个数是7-9;如果有超过7个数据成员类，请考虑分解为更小的类;
+ Inheritance("is a" Relationships) 
	+ 要么使用继承进行详细说明，要么就不要用它，如果某个类并未涉及为可被继承，就应该把它的成员定义为Non-virtual(c++)/final(Java)
	+ 遵循Liskov替换原则(Liskov Substitution Principle, LSP):派生类必须能通过基类的接口而被使用，且使用者无须了解两者之间的差异
	+ 派生类中的成员函数不要与基类中不可覆盖的成员函数同名
	+ 派生后覆盖了某个子程序，但在其中没做任何操作，这种情况也值得怀疑
	+ 尽量使用多态，避免大量的类型检查
		
		```cpp
		//使用多态来替代的case语句
		switch ( shape.type ) {
			case Shape_Circle:
				shape.DrawCircle();
				break;
			case Shape_Square:
				shape.DrawSquare();
				break;
		}
		//应该直接
		shape.Draw();
		```

	+ 尽量避免多重继承，其主要用途是定义“混合体”
	+ 如果多个类共享数据而非行为，应该创建这些类可以包含的共有对象
	+ 如果多个类共享行为而非数据，应该让它从共同的基类继承而来，并在基类里定义共用的子程序
	+ 如果多个类既共享数据也共享行为，应该让它们从一个共同的基类继承，并在基类里定义共有的数据和子程序。
	+ 当你想由基类控制接口时，使用继承；当你想自己控制接口时，使用包含。
+ Member Functions and Data
	+ 对其他类的子程序的间接调用要尽可能少
	+ 一般来说，应尽量减少类和类之间相互合作的范围
+ Constructors
	+ 如果可能，应该在所有的构造函数中初始化所有的数据成员(防御式编程)
	+ 优先使用深层复本，除非论证可行，才采用浅层复本 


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

### 8 Denfensive Programming(防御式编程)

#### 8.1 Protecting Your Program from Invalid Inputs

#### 8.2 Assertions

```java
// Java断言
assert denominator != 0 : "denominator is unexpectedly equal to 0.";

```

+ 断言主要用于开发和维护阶段，断言只是在开发阶段被编译到目标代码中，而在生成产品代码时并不编译进去
+ Building Your Own Assertion Mechanism

```cpp
//c++改进的Assert
#define ASSERT(condition, message) {    \
    if (!(condition)) {                 \
        LogError("Assertion failed: ",  \
            #condition, message);       \
        exit(EXIT_FAILURE);             \
    }                                   \
}

```

+ 避免把需要执行的代码放到断言中：当关闭断言功能时，编程器就会把这些代码排除在外了。
+ 用断言来注解并验证前条件和后条件(契约式设计design by contract)
+ 对于高健壮性的代码，应该先使用断言再处理错误。

#### 8.3 Erro-Handling Techniques (错误处理技术)

#### 8.4 Exceptions
+ 把异常当做正常处理逻辑的那种程序，都会遭受到与所有典型意大利面条式代码同样的可读性和可维护性的文星--Andy Hunt and Dave Thomas
+ 只有在真正例外的情况下才抛出异常。 由于调用子程序的代码需要了解调用代码中可能会抛出的异常，因此弱化了封装性。同时，代码的复杂度上升，这与第5章提出的软件的首要技术使命--管理复杂度--是背道而驰的。

#### 8.5 Barricade Your Program to Contain the Damage Caused by Errors
+ Relationship Between Barricade and Assertions
    + 隔栏外部程序应使用错误处理技术，格兰内部的程序应该使用断言技术

#### 8.6 Debugging Aids
+ Don't Automatically Apply Production Constraints to the Development Version
+ Introduce Debugging Aids Early
+ Use Offensive Programming
+ Plan to Remove Debugging Aids
    + 使用类似ant和make版本控制工具
    + 使用内置的预处理器
    
    ```cpp
    #define DEBUG
    
    #if defined(DEBUG)
        // debugging code
    #endif
    
    // 如果不喜欢#if defined()散布在代码的各处，可以用下面的方式
    
    #define DEBUG
    
    #if defined(DEBUG)
    #define DebugCode( code_fragment ) { code_fragment }
    #else
    #define DebugCode( code_fragment )
    #endif
    
    DebugCode(
        statement 1;
        statement 2;
        ...
        statement n;
    );
    ```

    + 编写自己的预处理器,例如在Java中可以写一个预编译器来处理#BEGIN DEBUG和#END DEBUG关键字，写一个脚本来调用该预编译器，然后再编译经过处理之后的代码
    + 使用调试存根(debuging stubs)
    
    ```cpp
    // 一段使用调试stub的子程序
    void DoSomething(
    	SOME_TYPE *pointer;
    	...
    	) {
    		// check parameter passed in 
    		CheckPointer(pointer);
    	}
    // 在开发阶段，CheckPointer()子程序会对传入的指针进行全面的检查
    void CheckPointer(void *pointer) {
    	// 检查1 -- 是否为NULL
    	// 检查2 -- 地址是否合法
    }
    //当代码准备妥当，将要编译为产品时，就可以替换为如下：
    void CheckPointer(void *pointer) {
    	// no code; just return to caller
    }
    ```

#### 8.7 Determining How Much Defensive Programming to Leaving in Production Code
#### 8.8 Being Defensive About Defensive Programming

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


