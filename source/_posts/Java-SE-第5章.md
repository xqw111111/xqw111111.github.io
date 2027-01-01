---
title: Java SE 第5章
date: 2026-12-30 23:12:43
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---

# Java SE 第 05 章｜Java 核心类与常用 API

> 含方法重载逐项解析、两种 switch 写法和面试题。

## 5.1 Object 与运行时类型

所有普通类都直接或间接继承 Object。数组也是对象。基本类型的值传给 Object 类型的形参时会发生装箱。

假设 `Product p = new Book();`，其中 Book 继承 Product。

| 表达式                          | 结果  | 判断依据                        |
| ------------------------------- | ----- | ------------------------------- |
| `p.getClass() == Book.class`    | true  | p 指向的对象实际类型恰好为 Book |
| `p.getClass() == Product.class` | false | 实际类型与 Product 不完全相同   |
| `p instanceof Product`          | true  | Book 是 Product 的子类          |

若 p 为 null，调用 `p.getClass()` 会抛出空指针异常，`p instanceof Product` 返回 false。

## 5.2 toString()

打印非空的普通对象时，`System.out.println(obj)` 会使用对象的 `toString()`。Object 的默认实现按“完整类名 + @ + 哈希值的十六进制表示”生成字符串。末尾的值不能当作内存地址。

重写时返回方便阅读的字符串，不要直接 print 输出，输出操作交给调用者。日志中避免包含密码、令牌等敏感字段。

## 5.3 equals() 与 hashCode()

**相等的对象必须具有相同的哈希值。** 哈希值相同的对象仍可能不相等，例如字符串 `"Aa"` 和 `"BB"` 的哈希值都是 2112。

- Object 默认按对象身份比较。自定义相等规则时要重写 `equals(Object other)`。写成 `equals(Student other)` 会形成重载，使用 `@Override` 可以及时发现错误。
- 相等关系应满足自反性、对称性、传递性和一致性。非空对象与 null 比较时应返回 false。
- 在 Student 练习中，学号唯一且不可修改。若只按学号判断相等，可以用 `Long.hashCode(studentId)` 计算哈希值。姓名或年龄不同不影响这个判断。
- HashSet 先根据哈希值缩小查找范围，再判断对象是否相等。若两个相等对象的哈希值不同，它们可能被重复加入集合。存入集合后修改参与哈希计算的字段，也可能导致按新哈希值找不到原对象。

## 5.4 String 常用方法

| 需求                 | 方法                         | 易错点                                                       |
| -------------------- | ---------------------------- | ------------------------------------------------------------ |
| 获取长度或字符       | `length()`、`charAt(i)`      | 按 UTF-16 代码单元计数                                       |
| 截取子串             | `substring(begin, end)`      | 左闭右开                                       |
| 查找位置             | `indexOf()`、`lastIndexOf()` | 找不到返回 −1                                                |
| 判断空字符串或纯空白 | `isEmpty()`、`isBlank()`     | 纯空格字符串长度不为零，但属于空白                           |
| 去除首尾空白         | `trim()`、`strip()`          | trim 处理编码值不大于 32 的字符，strip 使用 Character.isWhitespace 的规则 |
| 替换内容             | `replace()`、`replaceAll()`  | 前者按字面匹配，后者按正则表达式匹配，两者都能替换多处       |
| 分割字符串           | `split(regex)`               | 默认丢弃末尾空字段，传入负数作为第二个参数可保留             |

例如 `"a,b,,".split(",", -1)` 得到四个元素。按点号分割时要写 `split("\\.")`，Java 先把两个反斜杠解析为一个，正则表达式再将点号识别为普通字符。

| 其他常用操作       | 方法                                       |
| ------------------ | ------------------------------------------ |
| 包含、前缀、后缀   | `contains()`、`startsWith()`、`endsWith()` |
| 忽略大小写比较     | `equalsIgnoreCase()`                       |
| 连接数组中的字符串 | `String.join("-", arr)`                    |
| 获取字符数组       | `toCharArray()`                            |

## 5.5 StringBuilder 与 StringBuffer

| 类型          | 可变性                 | 适用场景                               |
| ------------- | ---------------------- | -------------------------------------- |
| String        | 内容不可变             | 保存文本、简单的一次性拼接             |
| StringBuilder | 可变，无内置同步保证   | 循环追加、每个线程独立使用             |
| StringBuffer  | 可变，主要操作提供同步 | 多线程共享同一缓冲区且需要同步单次操作 |

- 循环中对 String 反复使用 `+=`，每轮都需要处理已经累积的内容。追加 n 个固定长度片段时，累计复制成本通常为 O(n²)。使用 StringBuilder 追加后统一调用 `toString()`，总耗时通常与最终文本长度成正比。
- `append()` 返回当前对象的引用，因此能链式调用。`length()` 是已有长度，`capacity()` 是当前容量，无参构造的初始容量为 16。
- `toString()` 得到当时内容的不可变字符串，后续追加不会改变已取得的字符串。两个 StringBuilder 的 `equals()` 默认比较对象身份。
- 多线程服务里，方法内调用独立创建且不对外共享的 StringBuilder 可正常使用。StringBuffer 对单次调用的同步也不保证多个操作合在一起具有原子性。

## 5.6 包装类与自动装箱、拆箱

| 基本类型 | 包装类  | 基本类型 | 包装类    |
| -------- | ------- | -------- | --------- |
| byte     | Byte    | float    | Float     |
| short    | Short   | double   | Double    |
| int      | Integer | char     | Character |
| long     | Long    | boolean  | Boolean   |

包装类属于引用类型，因此具有以下特点：

- **可作为泛型类型参数**。例如 `List<Integer>` 是合法的，而 `List<int>` 不合法。
- **可以赋值为 `null`**。在实际业务中，可以利用这一特性区分数据缺失与数值为零的情况。例如，`Integer age = null;` 表示年龄未知，`Integer age = 0;` 表示年龄为零岁。

作为字段时，int 默认为 0，Integer 默认为 null。

| 写法              | 实际发生的转换                             |
| ----------------- | ------------------------------------------ |
| `Integer a = 10;` | 自动装箱，可理解为调用 Integer.valueOf(10) |
| `int b = a;`      | 自动拆箱，可理解为调用 a.intValue()        |
| `a++;`            | 先拆箱、加一，再把新值装箱并重新赋给 a     |

Integer 对象不可变。若另有 `Integer c = a;`，执行 `a++` 后，c 仍然指向原对象。对 null 拆箱会抛出 NullPointerException，因此年龄判断可以写成 `age != null && age >= 18`。

## 5.7 Integer 缓存与类型转换

`Integer.valueOf(int)` 至少缓存 −128 到 127（含两端）。范围之外仍可能复用对象，程序不能依赖 128 一定得到两个不同对象。

| 表达式                          | 比较规则                                     |
| ------------------------------- | -------------------------------------------- |
| 两个 Integer 使用 `==`          | 比较引用是否相同                             |
| Integer 与 int 使用 `==`        | Integer 拆箱后按数值比较，遇到 null 会抛异常 |
| `Objects.equals(a, b)`          | 可处理空引用。两个非空 Integer 按值比较      |
| `Integer.valueOf(1).equals(1L)` | false，Integer 与 Long 类型不同              |

`Integer.parseInt("123")` 返回 int，`Integer.valueOf("123")` 返回 Integer。字符串格式非法或数值超出 int 范围时，两者都会抛出 NumberFormatException。

### 课堂第四题｜包装类与方法重载

```java
public static void test(int a) {
    System.out.println("int");
}

public static void test(Integer a) {
    System.out.println("Integer");
}

public static void test(Object a) {
    System.out.println("Object");
}
```

判断以下调用分别会执行哪个方法。

```java
int a = 10;

Integer b = 10;

Object c = 10;

test(a);

test(b);

test(c);

test(10);

test(null);
```

**参考答案**

| 调用         | 输出      | 编译器怎样选择                                               |
| ------------ | --------- | ------------------------------------------------------------ |
| `test(a)`    | `int`     | a 声明为 int，直接匹配 test(int)，无需装箱                   |
| `test(b)`    | `Integer` | b 声明为 Integer。Integer 和 Object 版本都可用，Integer 更具体 |
| `test(c)`    | `Object`  | 赋值时 10 被装箱，但 c 声明为 Object。编译器按声明类型选择 Object 版本 |
| `test(10)`   | `int`     | 整数字面量 10 的类型是 int，直接匹配                         |
| `test(null)` | `Integer` | null 字面量可以传给两个引用类型，不能直接传给 int。Integer 是 Object 的子类，选更具体的 Integer 版本 |

**为什么最后一行不会报错？** 如果给该组方法再增加 `test(String a)`，那么 `test(null)` 会在编译时报歧义，因为 String 和 Integer 互不继承，无法选出唯一最具体的版本，同时可被父类子类接收的情况下子类更具体。

## 5.8 枚举与订单状态

枚举把变量的合法非空取值限定为一组预先声明的常量。每个常量对应一个固定实例，同一枚举类型可以直接用 `==` 比较。`status == OrderStatus.PAID` 在 status 为 null 时返回 false。

| 枚举常量  | 业务编码 | 中文描述 |
| --------- | -------- | -------- |
| UNPAID    | 0        | 待支付   |
| PAID      | 1        | 已支付   |
| SHIPPED   | 2        | 已发货   |
| COMPLETED | 3        | 已完成   |
| CANCELLED | 4        | 已取消   |

| 调用                                   | 结果或用途                                                   |
| -------------------------------------- | ------------------------------------------------------------ |
| `OrderStatus.PAID.name()`              | 声明名称 `"PAID"`                                            |
| `OrderStatus.PAID.ordinal()`           | 当前声明顺序，从 0 开始，此处为 1                            |
| `OrderStatus.values()`                 | 按声明顺序返回包含所有常量的数组                             |
| `OrderStatus.valueOf("PAID")`          | 按名称精确查找，区分大小写。传入不存在的名称会抛出 IllegalArgumentException |

**为什么数据库用 code？** 如果在 UNPAID 后面插入 PAYING，PAID 的 ordinal 会从 1 变成 2。旧数据中的 1 就可能被解释成支付中。显式给每个状态分配唯一且稳定的 code，调整声明顺序时就不会误读旧数据。

枚举可以有字段、构造方法和成员方法。常量列表必须写在最前面，以逗号分隔，以分号结束。枚举构造方法不能是 public 或 protected，省略权限修饰符时为 private。枚举内部的私有函数 fromCode() 可以直接读取 s.code，因为访问发生在声明私有字段的枚举类内部。

### 专题｜switch 语句与 switch 表达式

**先看整个 switch 是否产生一个可供外部使用的值。** 冒号和箭头是分支的写法，两种写法都可以用于 switch 语句，也都可以用于 switch 表达式。

| 对比项         | switch 语句                                     | switch 表达式                                              |
| -------------- | ----------------------------------------------- | ---------------------------------------------------------- |
| 主要用途       | 按条件执行打印、调用或赋值等操作                | 计算一个值，可赋给变量、传参或作为方法返回值               |
| 是否要求穷尽   | Java 17 普通枚举语句可以只处理部分常量          | 必须覆盖所有可能的非空取值。枚举常量已列全时可省略 default |
| 冒号分支       | 没有 break、return 等跳转时可能继续执行后续分支 | 也可能穿透，正常完成的路径必须产生值，可用 yield           |
| 箭头分支       | 只执行匹配的分支，不穿透                        | 单个表达式直接给出值，多行代码块用 yield 给出值            |
| break 与 yield | break 可结束当前 switch 语句                    | yield 将值交给当前 switch 表达式。不能用 break 给出结果    |
| 结尾分号       | 独立语句的右花括号后无需分号                    | 写成赋值或 return 语句时，整个语句末尾要有分号             |

**同一业务的两种实现**　下面的方法都根据订单状态生成操作提示，假设 status 非空。

#### 写法一 · switch 语句

```java
static String byStatement(OrderStatus status) {
    String message;
    switch (status) {
        case UNPAID:
            message = "请付款";
            break;
        case PAID:
            message = "等待发货";
            break;
        case SHIPPED:
            message = "请确认收货";
            break;
        default:
            message = "订单已结束";
    }
    return message;
}
```

这里由每个分支给外部变量 message 赋值。若删掉 UNPAID 分支的 break，程序会继续执行 PAID 分支，把“请付款”覆盖成“等待发货”。这就是分支穿透。

#### 写法二 · switch 表达式

```java
static String byExpression(OrderStatus status) {
    return switch (status) {
        case UNPAID -> "请付款";
        case PAID -> "等待发货";
        case SHIPPED -> {
            String action = "确认收货";
            yield "请" + action;
        }
        case COMPLETED, CANCELLED -> "订单已结束";
    };
}
```

在 SHIPPED 分支中，yield 把“请确认收货”交给 switch 表达式，外面的 return 再把这个值返回给调用者。这里列全了五个枚举常量。将来新增状态并重新编译时，遗漏分支会触发编译错误。

#### 箭头写法也能是语句

```java
static void notifyUser(OrderStatus status) {
    switch (status) {
        case UNPAID -> System.out.println("请付款");
        case SHIPPED -> System.out.println("请确认收货");
    }
}
```

该方法只打印提示，其他状态不执行操作。三个例子均使用 Java 17 常规枚举 switch。若 status 为 null，都会抛出 NullPointerException，default 也不能接住 null。

## 5.9 BigDecimal 与 BigInteger

### 为什么金额计算要注意创建方式

`double` 采用二进制浮点数表示，0.1 和 0.2 都无法用有限位二进制精确表示。直接相加得到 `0.30000000000000004`。金额可按最小货币单位用整数保存，或使用 BigDecimal 处理十进制运算。

| 写法                            | 含义                                             |
| ------------------------------- | ------------------------------------------------ |
| `new BigDecimal("0.1")`         | 直接解析十进制文本，精确表示 0.1                 |
| `new BigDecimal(0.1)`           | 精确保留传入的 double 实际值，连同已有的近似误差 |
| `BigDecimal.valueOf(0.1)`       | 根据 double 的标准字符串表示构造，此例得到 0.1   |
| `BigDecimal.valueOf(0.1 + 0.2)` | 加法先发生，已有误差不会自动消失                 |

### 数值比较与小数位

BigDecimal 的值等于未缩放整数乘以 10 的 −scale 次方。`199.90` 对应 19990 和 scale 2，`199.9` 对应 1999 和 scale 1。

```java
BigDecimal amount = new BigDecimal("199.90");
BigDecimal payment = new BigDecimal("199.9");
System.out.println(amount.equals(payment));          // false
System.out.println(amount.compareTo(payment) == 0);  // true
```

equals 同时比较数值和 scale，compareTo 比较数学数值。订单支付只要求金额在数值上相同，因此本题选择 compareTo。HashSet 使用 equals 判断是否相等，上述两个值在 HashSet 中会保留为两个元素。

### 算术与舍入

| 操作         | 调用                                         | 注意事项                                                     |
| ------------ | -------------------------------------------- | ------------------------------------------------------------ |
| 加减乘       | `a.add(b)`、`a.subtract(b)`、`a.multiply(b)` | BigDecimal 不可变，计算后必须使用返回值                      |
| 精确除法     | `a.divide(b)`                                | 若结果是无限循环小数，例如 10 ÷ 3，会抛出 ArithmeticException |
| 指定结果位数 | `a.divide(b, 2, RoundingMode.HALF_UP)`       | 保留两位小数，遇到恰好一半时向远离零的方向舍入               |
| 调整小数位   | `a.setScale(2, RoundingMode.HALF_EVEN)`      | 取最近值，恰好一半时选择末位为偶数的结果                     |
| 检查正数     | `a.signum() > 0`                             | 调用前应先处理 a 为 null 的情况                              |

例如 1.245 保留两位小数，HALF_UP 得到 1.25，HALF_EVEN 得到 1.24。负数的 DOWN 向零截断，FLOOR 向负无穷取整。

BigInteger 适用于超出 long 范围的整数。可通过十进制字符串构造，用 add、subtract、multiply、divide、remainder、pow 和 compareTo 进行运算。BigInteger 也不可变，divide 执行整数除法。

## 5.10 Math、System 与 Objects

| 任务         | 方法                                                | 关键区别                                                     |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------ |
| 数学运算     | `Math.abs`、`max`、`min`、`sqrt`、`pow`             | 静态方法，直接通过类名调用                                   |
| 取整         | `Math.ceil`、`floor`、`round`                       | 分别向正无穷、负无穷、最近整数取整。round 遇到正好一半时向正无穷方向取 |
| 检测整数溢出 | `Math.addExact`、`subtractExact`、`multiplyExact`   | 结果超出对应整数类型范围时抛出 ArithmeticException           |
| 时间         | `System.currentTimeMillis()`、`System.nanoTime()`   | 前者获取时间戳，后者取两次读数之差测量耗时                   |
| 复制数组     | `System.arraycopy(src, 1, dest, 0, 3)`              | 从源下标 1 复制 3 个元素到目标下标 0。对象数组复制引用       |
| 空值处理     | `Objects.equals(a, b)`、`Objects.requireNonNull(a)` | 前者可比较两个可能为空的引用，后者在 a 为空时抛出空指针异常  |
| 多字段哈希   | `Objects.hash(name, age)`                           | 参与哈希计算的字段应与 equals 的相等规则保持一致             |

Object 是类继承体系的根类。Objects 是 java.util 包中的工具类，需要导入才能直接使用简单类名。

## 面试题与答案
### 1. getClass() 和 instanceof 有什么区别？

getClass() 返回对象的实际运行时类型，与某个类的 Class 对象比较时要求类型完全一致。instanceof 可以匹配子类或接口实现类。空引用调用 getClass() 会抛异常，instanceof 返回 false。

### 2. 重写 equals() 为什么也要重写 hashCode()？

相等对象必须具有相同的哈希值。若只改 equals，两个业务上相等的对象可能得到不同的哈希值，HashSet 查找时就可能错过相等对象，导致重复添加。相同哈希值也可能来自不同对象，仍需要判断是否相等。

### 3. 为什么多线程后端服务也可以使用 StringBuilder？

判断依据是多个线程是否共享同一个可变对象。若每次请求都在方法内单独创建并使用 StringBuilder，没有把它暴露给其他线程，就不会发生共享修改。StringBuffer 对主要单次操作提供同步，复合操作仍需另外考虑并发控制。

### 4. StringBuilder 转成 String 后继续追加，之前拿到的 String 会变化吗？

不会。toString() 返回调用当时内容的不可变字符串。之后 append() 改变的是构建器当前保存的字符序列。若两个变量都指向同一个构建器，二者都会观察到追加的内容。

### 5. 为什么两个值为 127 的 Integer 用 == 比较为 true，128 却未必？

自动装箱会使用 Integer.valueOf。它保证缓存 −128 到 127，因此对应的装箱结果可以复用同一实例。128 是否复用取决于缓存范围。两个 Integer 使用 == 比较引用，业务中比较数值应使用 equals 或 Objects.equals。

### 6. 为什么包装类没有显式调用方法也可能发生空指针异常？

比较、算术运算和条件判断都可能触发自动拆箱。比如 Integer 类型的 age 和 18 比较，需要先取出 int 值。若 age 是 null，拆箱就会失败。应在表达式中先判断非空，利用短路求值避免继续拆箱。

### 7. 为什么枚举可以用 ==，却不建议把 ordinal() 写进数据库？

同一个枚举常量对应固定实例，比较引用即可判断是否为同一常量。ordinal 取决于声明顺序，插入新常量可能改变旧状态的序号。数据库需要使用独立、稳定的业务编码。

### 8. switch 语句与表达式的区别由箭头决定吗？

不由箭头决定。switch 表达式要提供一个值且分支必须穷尽，普通 switch 语句可以只执行某些操作。箭头分支不会穿透，冒号分支可能穿透。表达式中用 yield 交出分支结果，语句中常用 break 结束分支。

### 9. 为什么不建议直接用 double 创建金额？

十进制的 0.1 通常无法用有限位二进制精确表示。把 double 直接传给 BigDecimal 构造方法会保留这个近似值。金额源自十进制文本时可以直接解析字符串，避免先转成 double。

### 10. 支付金额为什么用 compareTo 而不用 equals？

compareTo 只比较数学数值，equals 还比较 scale。订单金额 199.90 和实付金额 199.9 应匹配，前者比较得到 0，后者返回 false。