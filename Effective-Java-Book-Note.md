#Note

## 创建和销毁对象

### Item1: 考虑用静态工厂方法代替构造器

```java

```

## 通用程序设计

### Item53：接口优先于反射机制

```java
package com.practice;

import java.util.Arrays;
import java.util.Set;

/**
 * Created by cyan on 2017/2/26.
 */
public class Test {
    @Override public String toString() {
       return String.format("(%03d)", 3);
    }
    public static void main(String[] args) {
        // Translate the class name into a Class object
        Class<?> cl = null;
        try {
            cl = Class.forName(args[0]);
        } catch (ClassNotFoundException e) {
            System.err.println("Class not found.");
            System.exit(1);
        }

        // Instantiate the class;
        Set<String> s = null;
        try {
            s = (Set<String>) cl.newInstance();
        } catch (IllegalAccessException e) {
            System.err.println("Class not accessible.");
            System.exit(1);
        } catch (InstantiationException e) {
            System.err.println("Class not instantiable.");
            System.exit(1);
        }

        // Exercise the set
        s.addAll(Arrays.asList(args).subList(2, args.length));
        System.out.println(s);
    }
}
```


### Item

