---
title: Java SE 第2章
date: 2026-12-24 21:46:12
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---

# Java SE 第 02 章｜基础语法与数据类型

> **复习主线**　先看变量里保存的值，再看一条语句改变了什么。数组和字符串都是引用类型，但数组元素可以修改，已有字符串对象的内容不能修改。

## 2.1 基本类型与引用类型

Java 是静态类型语言。变量的类型在编译时确定，之后的赋值必须与该类型兼容。

| 分类 | 类型      | 位数                       | 示例与注意事项                                      |
| ---- | --------- | -------------------------- | --------------------------------------------------- |
| 整数 | `byte`    | 8                          | 范围为 −128 至 127                                  |
| 整数 | `short`   | 16                         | 范围为 −32768 至 32767                              |
| 整数 | `int`     | 32                         | `int count = 10;`                                   |
| 整数 | `long`    | 64                         | `long id = 3000000000L;`，末尾加 L 表示长整数字面量 |
| 浮点 | `float`   | 32                         | `float rate = 0.5F;`                                |
| 浮点 | `double`  | 64                         | `double rate = 0.5;`，普通小数字面量默认为 double   |
| 字符 | `char`    | 16                         | `char c = '中';`，一个 UTF-16 代码单元              |
| 布尔 | `boolean` | 语言规范未规定统一存储大小 | 只能取 `true` 或 `false`                            |

`String` 是类，`int[]` 是数组类型，两者都属于引用类型。单引号的 `'A'` 是字符，双引号的 `"A"` 是字符串。

### 赋值时复制了什么

```java
int n = 10;
int m = n;
m = 20;                     // n 仍然是 10

int[] a = {1, 2};
int[] b = a;                // 复制引用，两个变量指向同一个数组
b[0] = 100;                 // a[0] 也变成 100
b = new int[]{4, 5};        // b 改为指向另一个数组
System.out.println(a[0]);   // 100
System.out.println(b[0]);   // 4
```

- `b[0] = 100` 的赋值目标是数组元素，所有指向该数组的引用都能观察到变化。
- `b = new int[]{4, 5}` 的赋值目标是变量 `b`，变量 `a` 保存的引用保持不变。
- 引用变量可以保存 `null`，表示不指向任何对象。通过空引用调用实例方法会抛出空指针异常（`NullPointerException`）。

## 2.2 类型转换与运算符

| 表达式或语句        | 结果       | 原因                             |
| ------------------- | ---------- | -------------------------------- |
| `double d = 5 / 2;` | `2.0`      | 先做整数除法，再将 2 转为 double |
| `(double) 5 / 2`    | `2.5`      | 除法前已将一个操作数转为 double  |
| `(double) (5 / 2)`  | `2.0`      | 加括号后，强制转换发生在除法之后 |
| `(int) -3.99`       | `-3`       | 对这个范围内的数向零截断         |
| `(byte) 128`        | `-128`     | 保留低 8 位，按有符号补码解释    |
| `"和为" + 1 + 2`    | `"和为12"` | 从左向右，先发生字符串拼接       |
| `1 + 2 + "元"`      | `"3元"`    | 先做整数加法，再拼接字符串       |

### 为什么 short 变量可以用 +=，却不能直接赋值为原变量加 1

```java
short s = 1;
// s = s + 1;              // 编译失败，右侧表达式的类型为 int
s += 1;                    // 此处相当于 s = (short) (s + 1)
System.out.println(s);     // 2
```

两个 `byte`、`short` 或 `char` 变量做普通加法时，操作数会先提升为 `int`。复合赋值包含向左侧变量类型的转换，仍可能发生溢出。

## 2.3 流程控制与数组

- 条件判断使用 `if` 或 `switch`，循环使用 `for` 或 `while`。`if` 和 `while` 的条件需要布尔值，不能用整数 1 代替。
- 数组长度固定。长度为 n 的数组，下标从 0 到 n − 1。创建 `new int[5]` 后，五个元素都初始化为 0。普通局部变量要先赋值再读取。
- 增强 for 适合读取元素。执行 `for (int num : nums) { num = 0; }` 只会改变局部变量。若要改写元素，可以用下标赋值。

| 需求                               | 写法                                         |
| ---------------------------------- | -------------------------------------------- |
| 数组长度、字符串长度、集合大小     | `nums.length`、`str.length()`、`list.size()` |
| 输出一维数组内容                   | `Arrays.toString(nums)`                      |
| 按升序排列整数数组，直接修改原数组 | `Arrays.sort(nums)`                          |
| 复制整数数组                       | `Arrays.copyOf(nums, nums.length)`           |
| 比较两个整数数组的元素及顺序       | `Arrays.equals(a, b)`                        |

使用表中数组工具方法前，在类定义上方添加 `import java.util.Arrays;`。

### 课堂练习｜一次遍历统计数组

```java
int[] nums = {12, 5, 8, 20, 3, 15};
int max = nums[0];
int min = nums[0];
long sum = 0;
int evenCount = 0;

for (int num : nums) {
    if (num > max) {
        max = num;
    }
    if (num < min) {
        min = num;
    }
    sum += num;
    if (num % 2 == 0) {
        evenCount++;
    }
}

double average = (double) sum / nums.length;
System.out.println(max + " " + min + " " + sum + " " + average + " " + evenCount);
```

按最大值、最小值、总和、平均值、偶数个数的顺序，输出 `20 3 63 10.5 3`。时间复杂度 O(n)，额外空间复杂度 O(1)。

本题给定了非空数组。用第一个元素初始化最值，能正确处理所有元素均为正数或均为负数的情况。原解中的 `sum * 1.0 / nums.length` 同样正确。这里改用 `long` 累加，避免较大的整数数组求和时发生 int 溢出。

## 2.4 方法与参数传递

`public static int add(int a, int b)` 中，`int` 表示返回值类型，`add` 是方法名，`a` 和 `b` 是形参。调用 `add(x, y)` 时，`x` 和 `y` 是实参。

**Java 只有值传递。** 调用方法时，形参取得实参值的副本。基本类型复制具体数值，引用类型复制引用。可以把下面的调用理解为在进入方法时分别执行了 `int[] arr = nums;` 和 `String str = s;`。

```java
public class PassDemo {
    static void change(int[] arr, String str) {
        arr[0] = 10;
        arr = new int[]{20, 30};
        arr[0] = 40;
        str = "World";
        System.out.println(str);      // World
    }

    public static void main(String[] args) {
        int[] nums = {1, 2};
        String s = "Hello";
        change(nums, s);
        System.out.println(nums[0]);  // 10
        System.out.println(s);        // Hello
    }
}
```

| 方法中的操作              | 实际改变的内容     | 调用者看到的结果   |
| ------------------------- | ------------------ | ------------------ |
| `arr[0] = 10`             | 原数组的第一个元素 | `nums[0]` 变成 10  |
| `arr = new int[]{20, 30}` | 形参 arr 的指向    | nums 仍指向原数组  |
| `arr[0] = 40`             | 新数组的第一个元素 | `nums[0]` 仍为 10  |
| `str = "World"`           | 形参 str 的指向    | s 仍指向 `"Hello"` |

**课堂疑问**　方法内部给 str 赋值成功了。外面的 s 仍指向原对象，因为两者是独立变量。即使把字符串换成可修改的数组，给形参重新赋值也无法改变实参变量的指向。

## 2.5 相等判断

| 比较目的                       | 推荐写法               | 判断依据                                                     |
| ------------------------------ | ---------------------- | ------------------------------------------------------------ |
| 比较两个 int                   | `x == y`               | 数值是否相同                                                 |
| 判断两个引用是否指向同一个对象 | `a == b`               | 指向同一对象或两者均为 null                                  |
| 比较两个非空字符串的内容       | `a.equals(b)`          | 字符序列是否一致，区分大小写                                 |
| 比较两个可能为 null 的字符串   | `Objects.equals(a, b)` | 两者均为 null 时返回 true，仅一个为 null 时返回 false，否则调用 equals |
| 比较两个 int 数组的内容        | `Arrays.equals(a, b)`  | 长度相同且对应位置元素相等                                   |

`equals()` 是方法，比较规则由类决定。`Object` 的默认实现采用对象身份比较。`String` 重写了它，数组沿用默认实现。使用 `Objects.equals` 前导入 `java.util.Objects`。

### 后端场景｜判断订单状态

```java
String status = new String("PAID");  // 模拟内容相同、对象不同的输入
System.out.println(status == "PAID");       // false
System.out.println("PAID".equals(status));  // true
status = null;
System.out.println("PAID".equals(status));  // false
```

固定状态值写在前面，能避免 status 为空时调用实例方法。判断变量是否为 null 可直接用 `status == null`。

## 2.6 字符串常量池与不可变性

### 内容相同的字符串有几个对象

```java
String a = "Hello";
String b = "Hello";
String c = new String("Hello");
String d = new String("Hello");

System.out.println(a == b);       // true
System.out.println(a == c);       // false
System.out.println(c == d);       // false
System.out.println(a.equals(c));  // true
```

相同的字符串字面量会复用常量池中的同一个字符串对象。每次执行 `new String(...)` 都会创建一个新的 String 对象。这里四个变量一共指向三个不同的字符串对象，四者内容一致。

### 为什么拼接结果有时能用 == 比较出 true

```java
String a = "Hello";
String b = "Hel" + "lo";
String part = "Hel";
String c = part + "lo";
System.out.println(a == b);          // true
System.out.println(a == c);          // false
System.out.println(a.equals(c));     // true
System.out.println(a == c.intern()); // true
```

- `"Hel" + "lo"` 是编译期常量表达式，和字面量 `"Hello"` 复用同一对象。
- 普通局部变量 part 参与的拼接在运行时生成新字符串。若改为 `final String part = "Hel";`，此处 part 成为常量变量，拼接结果可以在编译期确定。仅有 final 修饰并不保证初始化表达式是编译期常量。
- `intern()` 返回与当前字符串内容相同的池中代表对象。它不会改变 c 的指向。业务中比较字符串内容直接用 `equals()` 即可。

### 字符串不可变，为什么还能重新赋值

```java
String s = "Hello";
String t = s;
s.replace('H', 'Y');           // 没有接收返回值
System.out.println(s);         // Hello
s = s.replace('H', 'Y');       // 让 s 指向返回的字符串
System.out.println(s);         // Yello
System.out.println(t);         // Hello
```

不可变性约束的是已创建的字符串对象。变量 s 可以重新赋值，原来的对象仍然保存 `"Hello"`。这也让多个变量安全共享同一字符串，避免通过一个引用改动另一个引用看到的内容。

## 2.7 面试自测

1. 为什么 Java 只有值传递，却可以在方法中修改调用者传进来的数组？
2. 为什么两个字符串用 `==` 比较为 false，用 `equals()` 比较却为 true？
3. 所有类的 `equals()` 都按内容比较吗？举一个反例。
4. 字符串不可变，执行 `s += "!"` 时到底改变了什么？
5. 两个可能为空的字符串如何安全比较？如果业务要求两个空值也算不匹配呢？

### 参考答案

1. 形参复制了数组引用，两个变量起初指向同一数组，因此能修改共同访问的元素。给形参重新赋值只会改变形参自己的指向。
2. 两个变量可以指向不同的字符串对象，同时保存相同的字符序列。前者决定引用比较结果，后者决定字符串内容比较结果。
3. 默认实现判断对象身份。两个分别创建、元素一致的 int 数组，调用数组自身的 `equals()` 会返回 false。比较元素应使用 `Arrays.equals()`。
4. String 的不可变性是指字符串对象一旦创建，其内容就无法修改。
执行 s += "!" 时，实际上相当于执行 s = s + "!"。Java 会创建一个新的字符串对象，其内容为原字符串与 "!" 拼接后的内容，然后将新对象的引用赋值给变量 s。
整个过程中，改变的只是变量 s 所保存的引用，原字符串对象的内容始终没有发生变化，因此不违反 String 的不可变性。
5. 通常可用 `Objects.equals(a, b)`。如果任意一方为 null 都应返回 false，可以写 `a != null && a.equals(b)`。