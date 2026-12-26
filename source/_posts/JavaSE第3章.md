---
title: Java SE 第3章
date: 2026-12-26 17:09:48
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---

# Java SE 第 03 章｜面向对象编程基础

> **本章案例**　用一个商品类管理编号、名称、价格和库存。每件商品各自保存库存，所有商品共享累计创建数量。调用者可以购买、补货和查看库存，改动库存前必须通过业务检查。

## 3.1 类与对象

**类**定义一类对象有哪些属性、能执行哪些操作。**对象**是类的具体实例。**引用变量**保存用来访问对象的引用。

```java
Product a = new Product(10001L, "键盘", 29900, 10);
Product b = a;
b.purchase(3);
System.out.println(a.getStock());  // 7
System.out.println(a == b);        // true
```

第一行的 `Product` 是变量类型，`a` 是变量名。右侧 `new Product(...)` 创建对象并调用构造方法，赋值操作让 a 指向这个对象。第二行复制了引用，a 和 b 因此共享同一份库存。再次执行 `new Product(...)` 才会创建另一个商品对象。

这也解释了第二章的值传递。把 a 传给方法后，形参可以调用 `purchase(3)` 改变原对象的库存。如果给形参重新赋值，a 保存的引用不受影响。

## 3.2 成员变量与局部变量

| 对比项         | 实例变量         | 静态变量                     | 局部变量                   |
| -------------- | ---------------- | ---------------------------- | -------------------------- |
| 声明位置       | 类中、方法外     | 类中、方法外，用 static 修饰 | 方法、构造方法或代码块内   |
| 案例           | `stock`          | `productCount`               | 方法内计算出的 `remaining` |
| 归属           | 每个对象各自一份 | 同一个类共享一份             | 当前执行的局部作用域       |
| 默认初始化     | 有               | 有                           | 读取前必须明确赋值         |
| 可用访问修饰符 | 可以             | 可以                         | 不可以                     |

数值字段默认值为零，`boolean` 为 `false`，`char` 为 `'\u0000'`，引用类型为 `null`。方法形参在调用时从实参取得初始值。

## 3.3 构造方法

- 构造方法名与类名相同，不写返回值类型。写成 `public void Product()` 就成了普通方法。
- 对本章的普通类，如果没有显式声明任何构造方法，编译器会提供默认的无参构造方法。只要声明了任意构造方法，想继续用 `new Product()` 就要自己声明可访问的无参构造方法。
- 创建对象时可以选择不同的构造方法。多个构造方法可以共用同一套初始化与校验逻辑。

| 创建方式                             | 补充的默认值                             | 最终执行的初始化 |
| ------------------------------------ | ---------------------------------------- | ---------------- |
| `new Product()`                      | 编号 0、名称“未命名商品”、价格 0、库存 0 | 四参数构造方法   |
| `new Product(1L, "键盘", 29900)`     | 库存 0                                   | 四参数构造方法   |
| `new Product(1L, "键盘", 29900, 10)` | 无                                       | 四参数构造方法   |

**一次创建只计数一次。** 把 `productCount++` 放在完整构造方法的末尾。无参构造方法虽然调用另一个构造方法，整个过程只创建一个对象。价格或库存校验失败会提前抛出异常，计数不会增加。

## 3.4 this 的三种用法

| 表达式                             | 含义                                   |
| ---------------------------------- | -------------------------------------- |
| `this.price = price;`              | 左边是当前对象的字段，右边是同名形参   |
| `this.purchase(1)`                 | 在当前对象上调用购买方法               |
| `this(productId, name, price, 0);` | 调用本类另一个构造方法，使用同一个对象 |

如果单写 `price = price;`，同名形参会遮蔽字段。这条语句把形参的值赋给自己，字段没有得到传入的价格。

在 Java 17 中，`this(...)` 必须放在构造方法的第一条语句，构造方法之间不能循环调用。普通方法之间的调用没有这个首行限制。

## 3.5 封装与访问修饰符

封装的关键在于规定外部可以怎样读取和改变对象的状态。例如库存限定在 0 到 10000 之间，构造方法保证初始值合法，购买和补货方法负责保证每次修改仍在范围内。

| 权限        | 当前类 | 同包其他类 | 跨包子类 | 跨包普通类 |
| ----------- | ------ | ---------- | -------- | ---------- |
| `private`   | 可以   | 不可以     | 不可以   | 不可以     |
| 不写修饰符  | 可以   | 可以       | 不可以   | 不可以     |
| `protected` | 可以   | 可以       | 有条件   | 不可以     |
| `public`    | 可以   | 可以       | 可以     | 可以       |

访问权限表描述的是类中成员变量和成员方法的访问范围，前提是当前代码能够访问对应的类。
对于 protected 修饰的实例成员，同一个包中的其他类可以直接访问。不同包中的子类可以访问继承得到的成员，但通过对象引用访问时，该引用的声明类型必须是当前子类或当前子类的子类。
对于顶层类，只允许使用 public 或者不写访问修饰符，不能使用 private 和 protected。

**商品类的对外接口怎样设计？**

- 编号只提供 `getProductId()`，使用 `private final` 防止重新赋值。
- 名称和价格允许调整。构造方法和 `setPrice()` 共用价格校验，避免商品创建后被改成负价。
- 库存只提供读取、购买和补货方法。如果开放任意赋值的 `setStock()`，调用者就可能绕过业务规则。
- 计数由类自己维护，对外只提供静态读取方法。

## 3.6 static 静态成员

`p.getStock()` 读取具体商品的库存。`Product.getProductCount()` 读取整个类累计创建的商品数量，调用时无需先创建商品。

静态方法没有隐式的当前对象，所以不能直接使用 `this` 或直接读取实例字段。若已拿到商品引用 p，就可以在静态方法中执行 `p.getStock()`。同一个类的代码也可通过具体对象访问该类的私有字段。

### 初始化顺序

在不涉及继承的简单示例中，静态字段初始化和静态代码块按书写顺序执行一次。每创建一个对象，实例字段初始化和实例代码块按书写顺序执行，然后执行构造方法中剩余的代码。

```java
public class InitDemo {
    static { System.out.print("A"); }
    { System.out.print("B"); }
    public InitDemo() { System.out.print("C"); }

    public static void main(String[] args) {
        System.out.print("D");
        new InitDemo();
        new InitDemo();
    }
}
```

输出为 `ADBCBC`。启动器调用 main 之前先初始化入口类，所以 A 在 D 之前。两次创建对象分别打印 BC。

## 3.7 final 与常量

| 声明                                         | 是否共享     | 初始化后能否给变量重新赋值 |
| -------------------------------------------- | ------------ | -------------------------- |
| `private int stock;`                         | 每个对象一份 | 可以                       |
| `private static int productCount;`           | 类共享       | 可以                       |
| `private final long productId;`              | 每个对象一份 | 不可以                     |
| `public static final int MAX_STOCK = 10000;` | 类共享       | 不可以                     |

`final Product p` 初始化之后，p 不能指向另一个商品，仍可调用 `p.purchase(1)` 修改它的库存。对照第二章，String 对象的内容不可变，普通 String 变量仍可重新赋值。变量能否重新赋值和对象内部能否修改是两个问题。

`final` 修饰方法时禁止子类重写，修饰类时禁止继承。

## 3.8 方法重载

在同一个类中，多个方法可使用相同的方法名，通过不同的参数类型序列来区分。对本章的普通方法，判断时可以把方法名和按顺序排列的形参类型写在一起，这就是需要比较的方法签名。

| 第一种声明                | 第二种声明                       | 能否共存 | 原因                       |
| ------------------------- | -------------------------------- | -------- | -------------------------- |
| `boolean purchase()`      | `boolean purchase(int quantity)` | 可以     | 参数个数不同               |
| `void find(long id)`      | `void find(String name)`         | 可以     | 参数类型不同               |
| `void f(int x, String y)` | `void f(String y, int x)`        | 可以     | 参数类型顺序不同           |
| `void f(int x, int y)`    | `void f(int y, int x)`           | 不可以   | 两者都是 f(int, int)       |
| `boolean purchase(int n)` | `void purchase(int n)`           | 不可以   | 只改变返回类型             |
| `void f(int[] a)`         | `void f(int... a)`               | 不可以   | 可变参数在签名中按数组处理 |

单独改变访问权限、static 或参数名也不能构成重载。构造方法同样可以重载。完整案例的 `purchase()` 将默认购买数量 1 交给 `purchase(int)`，避免复制库存判断。

### 编译器如何选择重载

编译器根据实参的编译期类型选择适用的方法。先考虑无需装箱、拆箱或可变参数展开的调用，再考虑装箱、拆箱，最后考虑可变参数调用。在适用阶段内寻找最具体的方法，无法选出唯一目标时就会报错。

```java
public class OverloadDemo {
    static void find(long id) { System.out.println("按编号"); }
    static void find(String name) { System.out.println("按名称"); }

    public static void main(String[] args) {
        find(10001);     // int 可以扩大转换为 long
        find("10001");   // 双引号内的数字是字符串
    }
}
```

两行依次输出“按编号”和“按名称”。如果另有 `find(int id)`，第一行会精确匹配 int 版本。若只剩 `find(int id)`，则 `find(10001L)` 不能通过编译，方法调用不会自动把 long 缩小为 int。

## 3.9 包与 import

以 IDEA 项目中已标记为源码根目录的 src 为起点，保留原来的 Product 类，给测试类单独建包。

| 源文件路径                            | 包声明                    | 完整类名                     |
| ------------------------------------- | ------------------------- | ---------------------------- |
| `src/chapter03/Product.java`          | `package chapter03;`      | `chapter03.Product`          |
| `src/chapter03/demo/ProductDemo.java` | `package chapter03.demo;` | `chapter03.demo.ProductDemo` |

- `package` 声明当前文件中类型所在的包。包名通常全小写，源码目录按包名分层。
- `import chapter03.Product;` 让当前文件可以使用简单类名 Product。也可以直接写完整类名 `chapter03.Product`。
- `chapter03` 与 `chapter03.demo` 是两个独立的包。即使目录有包含关系，后者也不能直接访问前者的包级成员。导入类不会改变访问权限。
- 同包可见的类以及 `java.lang` 中的公共类通常不需要显式导入，所以可以直接写 String 和 System。
- `import java.util.*;` 仅按需导入该包的可访问类型，不会导入子包。若同时使用两个包中的同名类，例如 `java.util.Date` 和 `java.sql.Date`，至少有一个需要写完整类名。
- `import static chapter03.Product.MAX_STOCK;` 允许在当前文件直接写 `MAX_STOCK`。保留 `Product.MAX_STOCK` 则更容易看出常量来自哪个类。

## 综合练习｜跨包调用商品类

下面两个文件可以直接配合运行。单价使用整数，单位为分。库存必须处于 0 到 10000 之间。为练习重载，增加无参的 `purchase()`，每次默认购买一件。

### 文件一 · src/chapter03/Product.java

```java
package chapter03;

public class Product {
    private final long productId;
    private String name;
    private int price;
    private int stock;

    private static int productCount;
    public static final int MAX_STOCK = 10000;

    public Product() {
        this(0L, "未命名商品", 0, 0);
    }

    public Product(long productId, String name, int price) {
        this(productId, name, price, 0);
    }

    public Product(long productId, String name, int price, int stock) {
        validatePrice(price);
        if (stock < 0 || stock > MAX_STOCK) {
            throw new IllegalArgumentException("库存超出合法范围");
        }
        this.productId = productId;
        this.name = name;
        this.price = price;
        this.stock = stock;
        productCount++;
    }

    private static void validatePrice(int price) {
        if (price < 0) {
            throw new IllegalArgumentException("商品价格不能为负数");
        }
    }

    public boolean purchase() {
        return purchase(1);
    }

    public boolean purchase(int quantity) {
        if (quantity <= 0 || quantity > stock) {
            return false;
        }
        stock -= quantity;
        return true;
    }

    public boolean restock(int quantity) {
        if (quantity <= 0 || quantity > MAX_STOCK - stock) {
            return false;
        }
        stock += quantity;
        return true;
    }

    public long getProductId() { return productId; }
    public String getName() { return name; }
    public int getPrice() { return price; }
    public int getStock() { return stock; }
    public static int getProductCount() { return productCount; }

    public void setName(String name) {
        this.name = name;
    }

    public void setPrice(int price) {
        validatePrice(price);
        this.price = price;
    }

    public void showInfo() {
        System.out.println("商品编号为 " + productId + "，名称为 " + name);
        System.out.println("单价为 " + price + " 分，库存为 " + stock + " 件");
    }
}
```

### 文件二 · src/chapter03/demo/ProductDemo.java

```java
package chapter03.demo;

import chapter03.Product;

public class ProductDemo {
    public static void main(String[] args) {
        Product p = new Product(10001L, "机械键盘", 29900, 10);
        System.out.println(p.purchase());           // true，剩 9 件
        System.out.println(p.purchase(3));          // true，剩 6 件
        System.out.println(p.purchase(7));          // false，仍为 6 件
        System.out.println(p.restock(0));           // false
        System.out.println(p.restock(4));           // true，恢复到 10 件
        System.out.println(p.getStock());           // 10
        System.out.println(Product.getProductCount()); // 1
    }
}
```

### 用 CMD 在项目根目录运行

```bat
javac -encoding UTF-8 -d out src/chapter03/Product.java src/chapter03/demo/ProductDemo.java
java -cp out chapter03.demo.ProductDemo
```

### 课堂代码复盘

| 操作或问题                         | 预期行为             | 原因                                       |
| ---------------------------------- | -------------------- | ------------------------------------------ |
| 初始库存 10，补货 9990 件          | 成功，库存 10000     | 允许刚好达到上限                           |
| 库存已满，再补 1 件                | 失败，库存保持 10000 | 剩余容量为 0                               |
| 库存 10，补货 Integer.MAX_VALUE 件 | 失败，库存保持 10    | 先计算剩余容量，避免 stock + quantity 溢出 |
| 设置负数价格                       | 抛出异常，旧价格保留 | 先校验再赋值                               |
| 去掉四参数构造方法的 public        | 跨包调用编译失败     | 构造方法变成包级访问权限                   |
| 在测试类直接修改 p.stock           | 编译失败             | 私有字段只能按访问规则在类内部操作         |

本例练习单线程下的对象设计。多个线程共享同一商品时，库存检查和扣减需要统一的并发控制。计数的自增操作也存在并发更新丢失的风险。

## 面试自测

1. 为什么一次创建对象可以执行两个构造方法，却只统计一次？
2. 为什么把数组变量声明为 final 后还能修改数组元素？
3. 只修改返回值类型能构成重载吗？调用者可以忽略返回值时会发生什么问题？
4. 为什么已经导入了 Product，仍然无法调用它的某些构造方法？
5. 如何让两种购买方式遵守完全相同的库存规则？

### 参考答案

1. `this(...)` 把初始化工作交给同一个对象的另一个构造方法。只有完整构造方法在校验通过后执行一次计数。
2. final 限制变量再次赋值。修改数组元素会改变数组内部内容，变量中保存的引用保持不变。
3. 不能。普通方法的签名不包含返回类型。例如单独执行 `p.purchase(3);` 时，调用处没有接收返回值的变量，两种同参数声明无法靠返回值区分。
4. import 只用于简化类名的书写，不会改变访问权限。即使成功导入了 public 类，如果其构造方法为默认访问权限，其他包中的类仍然无法调用该构造方法。
5. 在 `purchase()` 里写 `return purchase(1);`。只有带数量参数的版本执行校验和扣减，这样默认购买一件也会检查库存。