---
title: Java SE 第4章
date: 2026-12-28 14:19:32
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---

# Java SE 第 04 章｜继承、多态、抽象类与接口

> **阅读代码时先回答两个问题。** 编译器根据引用的声明类型，能否找到可访问且参数匹配的成员？如果调用的是可重写的实例方法，实际对象会执行哪个实现？

本章以 Java 17 为准。前半章沿用商品与图书的例子，后半章用纸质书、电子书和电子发票区分抽象类与接口。文末精选 10 道面试题，附参考答案。

## 4.1 继承与访问权限

`class Book extends Product` 表示 Book 是 Product 的子类。Book 对象既有商品的编号、价格和库存，也可以有自己的作者和 ISBN。创建一本书时只创建一个 Book 对象。

- Java 的类只能有一个直接父类，可以多层继承。没有显式声明父类的普通类默认继承 Object。
- 构造方法不会被继承。子类可以在自己的构造方法中调用可访问的父类构造方法。
- 父类的私有字段不被子类继承，但子类对象仍包含父类声明的实例字段。例如，Book 可以通过继承的 `getStock()` 读取父类维护的私有库存。

### 跨包访问 protected 的限制

假设 Product 在 `shop` 包中声明了 `protected int price;`，Book 在另一个包中继承 Product。在 Book 的实例方法中，下面的访问结果不同。

| 写法                                 | 是否允许 | 判断理由                    |
| ------------------------------------ | -------- | --------------------------- |
| `this.price`                         | 允许     | 访问当前 Book 实例的字段    |
| `Book b = this;` 后访问 `b.price`    | 允许     | 引用 b 的声明类型为 Book    |
| `Product p = this;` 后访问 `p.price` | 编译失败 | 引用 p 的声明类型为 Product |

三行访问的是同一个对象。跨包子类通过对象引用访问父类声明的 protected 实例成员时，引用的编译期类型必须是当前子类或其子类型。同包访问不受这一额外限制。**import 只能简化类名，不能改变访问权限。**

## 4.2 super 与构造方法

| 语法               | 作用                             |
| ------------------ | -------------------------------- |
| `this(...)`        | 调用本类另一个构造方法           |
| `super(...)`       | 调用直接父类的构造方法           |
| `super.showInfo()` | 调用从父类一侧找到的具体方法实现 |
| `super.name`       | 访问父类中可见的同名字段         |

Java 17 中，显式的 `this(...)` 或 `super(...)` 必须写在构造方法的第一条语句，因此一个构造方法不能同时显式调用两者。普通子类的构造方法若没有写这两者，编译器会隐式调用 `super()`。若父类只有带参构造方法，子类就需要选择一个可访问的构造方法并传入相应参数。

以第三章的 Product 为例，`new Book(...)` 经由 `super(productId, name, price, stock)` 执行 Product 的构造方法。该构造方法里的 `productCount++` 会执行一次。整个过程只有一个 Book 对象，super 不会额外创建一个独立的 Product 对象。

### 重点题｜父子类的初始化顺序

假设在一次全新的程序运行中，先后两次执行 `new B()`。请写出完整输出。

```java
class A {
    static { System.out.println("A静态"); }
    { System.out.println("A实例"); }

    public A() {
        System.out.println("A构造");
    }
}

class B extends A {
    static { System.out.println("B静态"); }
    { System.out.println("B实例"); }

    public B() {
        System.out.println("B构造");
    }
}

public class InitOrderDemo {
    public static void main(String[] args) {
        B b1 = new B();
        B b2 = new B();
    }
}
```

**完整输出**

```text
A静态
B静态
A实例
A构造
B实例
B构造
A实例
A构造
B实例
B构造
```

| 执行阶段                   | 输出                       | 发生了什么                                                   |
| -------------------------- | -------------------------- | ------------------------------------------------------------ |
| 第一次使用 B，触发类初始化 | A静态、B静态               | 初始化子类之前先初始化其父类                                 |
| 第一个对象，初始化父类部分 | A实例、A构造               | B 的构造方法隐式调用 super()，A 的实例初始化块先于 A 构造方法中打印语句执行 |
| 第一个对象，初始化子类部分 | B实例、B构造               | A 的构造方法返回后，执行 B 的实例初始化块和构造方法中剩余的语句 |
| 第二个对象                 | A实例、A构造、B实例、B构造 | 两个类已经初始化过，只需完成新对象的实例初始化和构造         |

**容易弄反的顺序**　A 构造在 B 实例之前。B 必须等父类构造方法返回后才执行自己的实例初始化块。每个类内部，静态字段的普通初始化表达式和静态代码块按源码顺序执行，实例字段初始化表达式和实例代码块也按各自的源码顺序执行。若本类通过 this(...) 串联多个构造方法，本类的实例初始化块对同一对象只执行一次。

## 4.3 方法重写

子类可以为继承来的实例方法提供自己的实现。下例沿用第三章商品类的构造方法，假设 Product 已从原包正确导入，且类与所调用的构造方法均公开。

```java
class Book extends Product {
    private final String author;

    Book(long id, String name, int price, int stock, String author) {
        super(id, name, price, stock);
        this.author = author;
    }

    @Override
    public void showInfo() {
        super.showInfo();
        System.out.println("作者为" + author);
    }

    public String getAuthor() {
        return author;
    }
}
```

`@Override` 让编译器检查重写关系。如果误写成 `showInof()`，编译阶段就能发现。没有注解时，只要满足规则，重写仍会发生。

| 对比项       | 重载                        | 重写                                             |
| ------------ | --------------------------- | ------------------------------------------------ |
| 典型例子     | purchase() 与 purchase(int) | Book 重新实现 Product 的 showInfo()              |
| 方法名与参数 | 同名、参数类型序列不同      | 本章例子中同名、同参数类型序列                   |
| 返回值       | 单独改变返回值不能构成重载  | 基本类型或 void 须一致，引用返回值可缩小到子类型 |
| 访问权限     | 不作为重载判断依据          | 不能缩小                                         |
| 选择时机     | 编译期选定签名              | 普通虚方法调用在运行期确定对应实现               |

重写方法不能扩大允许抛出的受检异常范围。final 实例方法不能重写，private 方法不参与继承，静态方法同签名时属于隐藏。构造方法只能重载，不能重写。

| 父类方法 | 继承 | 重写（Override） | 隐藏（Hide） |
| :--- | :---: | :---: | :---: |
| 普通实例方法 | 可以 | 可以 | 不可以 |
| `abstract` | 可以 | 可以 | 不可以 |
| `final` | 可以 | 不可以 | 不可以 |
| `static` | 可以 | 不可以 | 可以 |
| `static final` | 可以 | 不可以 | 不可以 |
| `private` | 不可以 | 不可以 | 不可以 |
| `private static` | 不可以 | 不可以 | 不可以 |
| 构造方法 | 不可以 | 不可以 | 不可以 |

## 4.4 多态与动态绑定

沿用上面的 Book，假设 Product 公开了 showInfo()，且只有 Book 声明了 getAuthor()。

```java
Product p = new Book(1L, "示例图书", 9900, 20, "小林");
p.showInfo();              // 执行 Book.showInfo()
// p.getAuthor();          // 编译失败，Product 没有该方法
```

1. 编译器根据 p 的声明类型 Product 检查可访问的方法。只在 Book 中定义的 getAuthor() 无法通过 p 直接调用。
2. showInfo() 通过检查后，运行时根据 p 指向的 Book 对象执行 Book.showInfo()。本例还输出了商品信息，因为 Book 的方法体显式调用了 super.showInfo()。

### 重载和重写同时出现时怎么做题

```java
class BasePrinter {
    public void print(Object value) { System.out.println(1); }
    public void print(String value) { System.out.println(2); }
}

class ChildPrinter extends BasePrinter {
    @Override
    public void print(Object value) { System.out.println(3); }
}

public class DispatchDemo {
    public static void main(String[] args) {
        BasePrinter printer = new ChildPrinter();
        Object x = "Java";
        String y = "Java";
        printer.print(x);
        printer.print(y);
        printer.print("Hello");
        printer.print(new Object());
    }
}
```

| 调用                          | 编译期选中的签名 | 运行期使用的实现             | 输出 |
| ----------------------------- | ---------------- | ---------------------------- | ---- |
| `printer.print(x)`            | print(Object)    | 子类重写了这一版本           | 3    |
| `printer.print(y)`            | print(String)    | 子类继承了父类的 String 版本 | 2    |
| `printer.print("Hello")`      | print(String)    | 同上                         | 2    |
| `printer.print(new Object())` | print(Object)    | 子类重写了这一版本           | 3    |

**分清两个变量的作用。** 参数 x 的声明类型决定重载选择。接收调用的 printer 所指向的实际对象决定重写实现。运行时不会根据 x 实际指向字符串而重新选择重载。

字段访问和静态方法调用在编译期依据所用表达式的类型确定。若父子类都声明了 num，`Product p = new Book(...)` 后访问 `p.num` 选择 Product 的字段，前提是该字段可访问。静态方法推荐用类名直接调用。

## 4.5 向上转型与向下转型

```java
Book book = new Book(2L, "示例图书", 9900, 20, "小林");
Product p = book;                     // 向上转型，自动完成
Book sameBook = (Book) p;             // 向下转型，进行运行时类型检查
System.out.println(p == sameBook);    // true
System.out.println(sameBook.getAuthor()); // 小林
```

向下转型成功后得到指向原对象的引用，原变量 p 的声明类型仍是 Product。若 p 指向普通 Product 对象，强制转换为 Book 会抛出 `ClassCastException`。若 p 为 null，`(Book) p` 的结果仍为 null，不会因此创建对象。

## 4.6 instanceof 与模式匹配

```java
if (p instanceof Book b) {
    System.out.println(b.getAuthor());
}
```

Java 17 支持上面的写法。只有 p 实际指向 Book 或其子类的实例时，判断才成立，并将同一对象的引用绑定给 b。null 参与 instanceof 判断时结果为 false。

若只需展示商品，直接调用 `p.showInfo()` 就能获得多态行为。仅当需要访问 Book 独有的能力时，才考虑用类型判断获得更具体的引用。

## 4.7 抽象类

本节另建 `chapter04.delivery` 包，使用一份精简的 Product。原来的商品库存练习可以保持不变。

现在要求每件商品都展示名称和类型。商品名称保存在每个对象自己的字段中，展示格式统一。至于类型，纸质书应返回“纸质书”，电子书应返回“电子书”。抽象类可以写好共同逻辑，把变化部分交给具体子类。

```java
abstract class Product {
    private final String name;

    protected Product(String name) {
        this.name = name;
    }

    public abstract String getType();

    public void showInfo() {
        System.out.println(name + "（" + getType() + "）");
    }
}
```

- `abstract class` 表示抽象类，不能直接执行 `new Product(...)`，但可以声明 Product 类型的变量。
- 抽象方法声明了方法名、参数和返回类型，没有方法体，以分号结尾。类声明抽象方法后必须是抽象类。抽象类也可以没有抽象方法。
- 具体子类必须为尚未实现的抽象方法提供实现，否则该子类也要声明为 abstract。抽象方法不能同时是 private、static 或 final。
- 抽象类可以有构造方法。创建具体子类时，`super(name)` 调用父类构造方法，初始化同一个对象中的 name 字段。
- `showInfo()` 已经有具体实现。父类方法中调用的 `getType()` 相当于 `this.getType()`，也会根据当前对象进行动态分派。

## 4.8 接口

假设电子书和电子发票都支持下载。下载服务只关心传入对象是否提供 `download()`。定义 `Downloadable` 接口后，电子发票可以独立实现下载功能，无需继承 Product。

```java
interface Downloadable {
    void download();
}
```

### 接口中的成员

| 声明                             | 含义                                                     |
| -------------------------------- | -------------------------------------------------------- |
| `void download();`               | 隐含 public abstract。实现方法必须声明为 public          |
| `int MAX_RETRIES = 3;`           | 隐含 public static final，接口没有每个对象独享的实例字段 |
| `default void preview() { ... }` | 默认实例方法，提供可继承、可重写的实现                   |
| `static void check() { ... }`    | 接口静态方法，通过接口名调用，不能通过实现类继承         |
| `private void log() { ... }`     | Java 9 起支持，供接口内部有方法体的方法复用              |

接口不能直接实例化，没有构造方法。类用 implements 实现接口，一次可以实现多个。接口之间使用 extends，也可以同时继承多个接口。两个互不相关的接口若提供同签名默认方法，且类未从父类获得优先的实现，通常要显式重写以消除冲突。

| 接口方法 | 子接口继承 | 实现类继承 | 重写 | 隐藏 |
| :--- | :---: | :---: | :---: | :---: |
| `abstract` | 可以 | 可以 | 可以 | 不可以 |
| `default` | 可以 | 可以 | 可以 | 不可以 |
| `static` | 不可以 | 不可以 | 不可以 | 不可以 |
| `private` | 不可以 | 不可以 | 不可以 | 不可以 |
| `private static` | 不可以 | 不可以 | 不可以 | 不可以 |

### 综合练习｜一个文件运行完整例子

文件路径为 `src/chapter04/delivery/DeliveryDemo.java`。这个文件已经包含前面的抽象类和接口，在新包中只需复制一次。文件里只有 DeliveryDemo 是 public 顶层类。

```java
package chapter04.delivery;

abstract class Product {
    private final String name;

    protected Product(String name) {
        this.name = name;
    }

    public abstract String getType();

    public void showInfo() {
        System.out.println(name + "（" + getType() + "）");
    }
}

interface Downloadable {
    void download();
}

class PaperBook extends Product {
    public PaperBook(String name) {
        super(name);
    }

    @Override
    public String getType() {
        return "纸质书";
    }
}

class EBook extends Product implements Downloadable {
    public EBook(String name) {
        super(name);
    }

    @Override
    public String getType() {
        return "电子书";
    }

    @Override
    public void download() {
        System.out.println("下载电子书");
    }
}

class Invoice implements Downloadable {
    @Override
    public void download() {
        System.out.println("下载电子发票");
    }
}

public class DeliveryDemo {
    static void startDownload(Downloadable file) {
        file.download();
    }

    public static void main(String[] args) {
        PaperBook paper = new PaperBook("Java 入门");
        EBook ebook = new EBook("Java 入门");
        Invoice invoice = new Invoice();

        Product[] products = {paper, ebook};
        for (Product p : products) {
            p.showInfo();
        }

        startDownload(ebook);
        startDownload(invoice);

        Product p = ebook;
        Downloadable d = ebook;
        System.out.println(p == d);
    }
}
```

**预期输出**

```text
Java 入门（纸质书）
Java 入门（电子书）
下载电子书
下载电子发票
true
```

示例中的下载方法只打印提示，不执行网络请求。这里分别从商品和可下载对象两个角度使用同一个 EBook，最后一行验证两份引用指向同一对象。

| 表达式                   | 能否编译 | 原因                             |
| ------------------------ | -------- | -------------------------------- |
| `p.showInfo()`           | 能       | 声明类型 Product 提供该方法      |
| `p.download()`           | 不能     | Product 未声明 download()        |
| `d.download()`           | 能       | 声明类型 Downloadable 提供该方法 |
| `d.showInfo()`           | 不能     | 接口未声明 showInfo()            |
| `startDownload(paper)`   | 不能     | PaperBook 没有实现 Downloadable  |
| `startDownload(invoice)` | 能       | Invoice 满足方法参数要求         |

## 4.9 抽象类与接口的区别

| 对比项     | 抽象类                               | 接口                                           |
| ---------- | ------------------------------------ | ---------------------------------------------- |
| 常见用途   | 为同类对象复用状态、初始化与部分行为 | 让不同类遵循同一套调用约定                     |
| 关键字     | abstract class，子类用 extends       | interface，实现类用 implements                 |
| 构造方法   | 可以有，用于初始化父类部分           | 没有                                           |
| 实例字段   | 可以有                               | 没有，接口字段隐含 public static final         |
| 方法实现   | 抽象方法和普通方法可以共存           | 支持 abstract, default, static and private 方法 |
| 数量限制   | 一个类只有一个直接父类               | 一个类可以实现多个接口                         |
| 直接实例化 | 不可以                               | 不可以                                         |
| 本章场景   | 商品共享名称和展示逻辑               | 电子书与电子发票都支持下载                     |

**怎么选？** 如果多个子类需要共用字段、构造校验和业务流程，可考虑抽象类。如果调用者只依赖某个操作，比如下载、支付或发送通知，用接口表达调用约定。一个类可以同时继承抽象类并实现接口。

## 第四章面试题与参考答案

### 1. 什么是多态？多态有什么好处？

父类或接口类型的引用可以指向不同的子类或实现类对象。调用同一个实例方法时，实际对象决定使用哪个重写实现。这样调用方可以复用同一段逻辑。比如下载服务只需要调用 file.download()，未来新增可下载的报告类，实现同一个接口后就能传给现有方法。

### 2. 为什么父类引用指向子类对象时，可以调用子类重写的方法，却无法直接调用子类独有的方法？

编译器先检查引用的声明类型。父类声明过 showInfo()，所以调用能够通过编译，运行时再根据实际对象选择子类的重写实现。父类没有声明 getAuthor()，编译器无法保证所有商品都有作者，因此调用在编译阶段就失败了。

### 3. 向下转型是否会创建新的对象？

不会。成功的向下转型让我们获得一份类型更具体的引用，仍然指向原对象。对于非空引用，JVM 会检查实际对象是否兼容目标类型，不兼容就抛出 ClassCastException。原变量的声明类型不会被改写。

### 4. 为什么成员变量和静态方法不具有多态性？

字段访问和静态方法调用都在编译期确定目标。父子类同名字段各自占有自己的存储位置，编译器根据访问表达式的类型选定字段。静态方法属于类，调用时不需要当前实例。子类声明同签名静态方法属于隐藏，不会根据实际对象动态选择实现。

### 5. 重载和重写分别在什么阶段确定调用的方法？

重载在编译期确定。编译器根据接收者和实参的编译期类型等信息选择方法签名。对于可动态分派的实例方法，运行时再根据接收者的实际对象类型，确定该签名对应的重写实现。调用时先选签名，再选实现，两个步骤可以出现在同一行代码中。

### 6. 子类会继承父类构造方法吗？父类只有带参构造方法时，子类该怎么写？

不会。Java 17 中，如果子类构造方法没有显式调用 this(...) 或 super(...)，编译器会尝试插入 super()。父类没有可访问的无参构造方法时，这一步就会失败。子类应显式调用可访问的带参父类构造方法，或者通过 this(...) 转到最终完成该调用的本类构造方法。

### 7. 方法重写对参数、返回值、访问权限和异常有什么要求？

本章的普通方法要求方法名和参数类型序列相同。基本类型返回值或 void 必须保持一致，引用返回值允许缩小为原类型的子类型。访问权限可以扩大，不能缩小。重写方法不能新增父类方法声明范围之外的受检异常。

### 8. 抽象类实现接口后，可以只实现部分方法吗？剩余方法需要再写一遍声明吗？

可以只实现部分方法，也不必重复声明未实现的方法。比如 PaymentService 声明了 pay 和 refund，AbstractPayment 可以只实现 refund。第一个具体子类必须为尚未实现的方法提供实现，否则它也必须声明为抽象类。

### 9. 抽象类和接口有什么区别？项目中如何选择？

抽象类可以定义实例字段和构造方法，适合让一组相关类型共用状态、校验和部分业务逻辑。接口定义调用方可以依赖的操作，允许彼此无继承关系的类提供同一种能力。一个类只能直接继承一个类，却能实现多个接口。例如电子书复用商品类的名称和价格，又与电子发票共同实现下载接口。