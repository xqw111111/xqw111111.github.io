---
title: Java SE 第6章
date: 2027-01-02 15:28:22
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---

# JavaSE 第六章 异常处理

## 1. 异常体系与编译检查

Java 用对象描述异常。创建异常对象后，只有执行 `throw` 或运行中出现相应错误，正常执行流程才会被打断。

```java
IllegalArgumentException e = new IllegalArgumentException("金额无效");
System.out.println("A");  // 会执行
throw e;                 // 从这里开始寻找匹配的处理器
```

`Throwable` 是所有可抛出类型的共同父类。通常会遇到以下三类。

| 类型                      | 例子                                                      | 编译器是否要求捕获或声明 |
| ------------------------- | --------------------------------------------------------- | ------------------------ |
| 受检异常                  | IOException、SQLException、自定义的 SqlExecutionException | 是                       |
| RuntimeException 及其子类 | IllegalArgumentException、NullPointerException            | 否                       |
| Error 及其子类            | StackOverflowError、OutOfMemoryError                      | 否                       |

<div style="height: 24px;"></div>

![Java异常继承结构图](https://limjunho.github.io/assets/JAVA/Exception/1.png)

严格来说，除 `RuntimeException` 和 `Error` 这两条继承分支外，其他 `Throwable` 类型都属于受检类型。受检异常也在运行时抛出，编译器提前检查的是代码是否捕获或声明了它。

| 情况                           | 常用异常                                             |
| ------------------------------ | ---------------------------------------------------- |
| 参数不合法，例如取款金额为负   | IllegalArgumentException                             |
| 对象当前状态不允许操作         | IllegalStateException                                |
| 将不合法的文本转换成数字       | NumberFormatException，继承 IllegalArgumentException |
| 对 null 调用实例方法或自动拆箱 | NullPointerException                                 |
| 整数除以零                     | ArithmeticException                                  |
| 数组下标越界                   | ArrayIndexOutOfBoundsException                       |
| 引用强制转换失败               | ClassCastException                                   |

## 2. throw、throws 与异常传播

| 关键字   | 位置               | 含义                                       |
| -------- | ------------------ | ------------------------------------------ |
| `throw`  | 方法体等执行代码中 | 抛出一个异常对象，中断当前正常流程         |
| `throws` | 方法或构造器声明中 | 声明可能向调用者传播的异常类型，可列出多个 |

```java
public void execute(String sql) throws SqlExecutionException {
    if (sql == null || sql.isBlank()) {
        throw new SqlExecutionException("SQL不得为空或空白字符串");
    }
    System.out.println(sql);
}
```

调用 `execute()` 的代码必须捕获或继续声明这个受检异常。即使传入的是合法字符串，编译器仍按方法声明检查。

当 `main()` 调用 `test()`，而 `test()` 中执行了 `throw e`，Java 会先查找当前方法中匹配的处理器，再沿调用栈向上查找。异常退出的方法不会从出错点恢复执行。若始终无人捕获，当前线程终止。

### catch 匹配规则

按代码顺序寻找第一个能接收实际异常对象的 `catch`，子类写在父类前面。

```java
try {
    account.withdraw(amount);
} catch (InsufficientBalanceException e) {
    System.out.println("余额不足，请调整取款金额");
} catch (BusinessException e) {
    System.out.println(e.getCode() + " " + e.getMessage());
} catch (IllegalArgumentException e) {
    System.out.println(e.getMessage());
}
```

多个处理逻辑相同的异常可以共用一个分支，如 `catch (NumberFormatException | ArithmeticException e)`。同一分支中列出的类型之间不能有父子关系。

### 方法重写

若父类方法声明 `throws IOException`，子类重写时可以保留、取消，或改为更具体的 `FileNotFoundException`。不能扩大为 `Exception`，也不能新增父类声明未覆盖的受检异常。非受检异常不受此限制。

原因是调用者可能通过父类引用调用子类方法，编译器依据父类的方法声明检查异常。

## 3. finally 与返回值

离开 `try` 或已执行的 `catch` 时通常会执行 `finally`，即使遇到了 `return` 或仍有异常向外传播。JVM 被强制终止等情况例外。

```java
static int test() {
    int a = 10;
    try {
        return a;
    } finally {
        a = 20;
    }
}
```

先求出返回表达式的值 10，再执行 `finally`。修改局部变量不会改变已保存的返回值。

| try 中准备返回的值                      | finally 中执行的操作               | 调用者得到的结果          |
| --------------------------------------- | ---------------------------------- | ------------------------- |
| 整数 10                                 | 将局部变量改成 20                  | 10                        |
| 指向内容为 Java 的 StringBuilder 的引用 | `sb.append("SE")`                  | 同一对象，内容变为 JavaSE |
| 同上                                    | `sb = new StringBuilder("Python")` | 原对象，内容仍为 Java     |
| 整数 10                                 | `return 20;`                       | 20                        |
| 已抛出异常，等待向外传播                | `return 20;`                       | 20，原异常被覆盖          |

避免在 `finally` 中写 `return`。如果 `finally` 自己又抛出异常，也可能掩盖原异常。

## 4. 异常信息与异常链

| 方法                | 用途                             |
| ------------------- | -------------------------------- |
| `getMessage()`      | 取得详细信息，可能为 null        |
| `toString()`        | 默认显示异常类名及可用的详细信息 |
| `printStackTrace()` | 打印调用栈、原因链及被抑制的异常 |
| `getCause()`        | 获取引发当前异常的原因对象       |
| `getSuppressed()`   | 获取被抑制的异常数组             |

转换异常时保留原始原因，便于通过 `Caused by` 追查底层错误。

```java
try {
    return Files.readString(Path.of("config.txt"));
} catch (IOException e) {
    throw new BusinessException(1004, "配置读取失败", e);
}
```

## 5. 练习一  银行账户与业务异常

### BusinessException.java

两个异常类可以放在同一个 BusinessException.java 中。余额不足异常采用包级访问权限，供同包代码使用。

```java
package chapter06;

public class BusinessException extends RuntimeException{
    private final int code;

    public BusinessException(int code,String message){
        super(message);
        this.code=code;
    }

    public BusinessException(int code,String message,Throwable cause){
        super(message,cause);
        this.code=code;
    }

    public int getCode(){
        return code;
    }
}

class InsufficientBalanceException extends BusinessException{
    public InsufficientBalanceException(int code,String message){
        super(code,message);
    }

    public InsufficientBalanceException(int code,String message,Throwable cause){
        super(code,message,cause);
    }
}
```

### 错因分析

| 原代码中的问题            | 具体后果                                           | 修改方式                                |
| ------------------------- | -------------------------------------------------- | --------------------------------------- |
| 构造器漏掉余额赋值        | 合法账户的余额也为 null                            | `this.balance = balance;`               |
| 金额转 int 再比较         | 0.99 和 -0.99 都截断为 0，100.01 和 100 也无法区分 | 判断正负用 signum，比较金额用 compareTo |
| 忽略 add、subtract 的结果 | BigDecimal 不可变，原余额保持不变                  | 将结果重新赋给 balance                  |
| 给自己存款、从对方取款    | 资金方向相反                                       | 自己取款，对方存款                      |
| 先扣款才发现收款方冻结    | 转账失败后，付款方余额已减少                       | 在扣款前检查收款方状态                  |

### BankAccount.java

```java
package chapter06;

import java.math.BigDecimal;

public class BankAccount {
    private final long accountId;
    private BigDecimal balance;
    private boolean frozen;

    public BankAccount(long accountId, BigDecimal balance) {
        if (balance == null || balance.signum() < 0) {
            throw new IllegalArgumentException("初始余额不得为空或负数");
        }
        this.accountId = accountId;
        this.balance = balance;
    }

    private void checkActive() {
        if (frozen) {
            throw new BusinessException(1002, "账户已冻结");
        }
    }

    private void validate(BigDecimal amount) {
        checkActive();
        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException("金额必须大于零");
        }
    }

    public void deposit(BigDecimal amount) {
        validate(amount);
        balance = balance.add(amount);
    }

    public void withdraw(BigDecimal amount) {
        validate(amount);
        if (balance.compareTo(amount) < 0) {
            throw new InsufficientBalanceException(1001, "余额不足");
        }
        balance = balance.subtract(amount);
    }

    public void transfer(BankAccount target, BigDecimal amount) {
        if (target == null) {
            throw new IllegalArgumentException("目标账户不得为空");
        }
        if (target == this) {
            throw new BusinessException(1003, "不得向自身账户转账");
        }
        target.checkActive();
        withdraw(amount);
        target.deposit(amount);
    }

    public void freeze() {
        frozen = true;
    }

    public void unfreeze() {
        frozen = false;
    }

    public BigDecimal getBalance() {
        return balance;
    }
}
```

在本题的单线程条件下，先调用 `target.checkActive()`，再由 `withdraw()` 检查转出方状态、金额和余额。扣款前已排除题目中约定的失败情况。类内可以访问同类其他实例的私有方法。

**抛出异常不会自动撤销已经完成的修改。** 真实的并发转账还要考虑事务与并发控制。

| 测试场景                                     | 预期结果                                            |
| -------------------------------------------- | --------------------------------------------------- |
| 初始余额 -0.01                               | IllegalArgumentException                            |
| A 有 100 元，取 100.01 元                    | InsufficientBalanceException，错误码 1001，余额不变 |
| A 有 100 元，B 有 20 元，向冻结的 B 转 10 元 | BusinessException，错误码 1002，余额仍为 100 和 20  |
| 向自己转账                                   | BusinessException，错误码 1003                      |
| A 有 100 元，B 有 20 元，转账 0.01 元        | A 为 99.99 元，B 为 20.01 元                        |

## 6. 练习二  try-with-resources

### DatabaseConnection.java

```java
package chapter06;

public class DatabaseConnection implements AutoCloseable {
    private final String connection;

    public DatabaseConnection(String connection) {
        this.connection = connection;
        System.out.println("连接 " + connection + " 已建立");
    }

    public void execute(String sql) throws SqlExecutionException {
        if (sql == null || sql.isBlank()) {
            throw new SqlExecutionException("SQL不得为空或空白字符串");
        }
        System.out.println(sql);
    }

    @Override
    public void close() {
        System.out.println("连接 " + connection + " 已关闭");
    }
}
```

### SqlExecutionException.java

```java
package chapter06;

public class SqlExecutionException extends Exception {
    public SqlExecutionException(String message) {
        super(message);
    }

    public SqlExecutionException(String message, Throwable e) {
        super(message, e);
    }
}
```

`sql == null || sql.isBlank()` 利用了短路求值。左侧为 true 时跳过右侧，避免对 null 调用方法。空串、纯空格、制表符和换行组成的字符串都能被 `isBlank()` 识别。此练习模拟执行过程，只校验输入是否为空白。

建立和关闭连接时都打印连接编号，便于核对两个连接的关闭顺序。

### 测试入口 Test.java

```java
package chapter06;

public class Test {
    public static void main(String[] args) {
        try (DatabaseConnection d1 = new DatabaseConnection("1");
             DatabaseConnection d2 = new DatabaseConnection("2")) {
            d1.execute("SELECT 1");
            d2.execute("   ");
        } catch (SqlExecutionException e) {
            System.out.println("捕获错误：" + e.getMessage());
        } finally {
            System.out.println("操作结束");
        }
    }
}
```

实际输出如下。

```text
连接 1 已建立
连接 2 已建立
SELECT 1
连接 2 已关闭
连接 1 已关闭
捕获错误：SQL不得为空或空白字符串
操作结束
```

| 位置        | 用途                                                         |
| ----------- | ------------------------------------------------------------ |
| `try (...)` | 声明并初始化资源，或引用已赋值、final 或事实上 final 的资源变量 |
| `{ ... }`   | 调用 execute 等业务方法                                      |
| `catch`     | 处理资源初始化、使用或关闭过程中传播出来的匹配异常           |
| `finally`   | 执行最后的清理操作                                           |

资源类型必须实现 `AutoCloseable`。按声明顺序初始化，按相反顺序关闭已成功初始化的非空资源。若创建 d2 时抛出异常，d1 仍会关闭。自动关闭发生在对应的 `catch` 和 `finally` 之前。

## 7. 面试题与答案

### 1. 为什么 SqlExecutionException 要声明，BusinessException 可以省略声明？

前者直接继承 Exception，属于受检异常。后者继承 RuntimeException，编译器不强制捕获或声明。两者都可以被捕获。

### 2. 为什么余额不足异常必须写在业务异常前面？

它是 BusinessException 的子类。父类分支若写在前面，就会先匹配所有子类异常，导致后面的子类分支无法通过编译。

### 3. try 中有 return，finally 还会执行吗？

通常会。先计算返回值，再执行 finally。若返回的是引用，修改同一个对象的内容对调用者可见。finally 自己的 return 或 throw 会覆盖原来的退出结果。

### 4. execute 和 close 同时抛出异常，catch 收到哪个？

使用 try-with-resources 时，execute 抛出的异常是主异常。关闭失败的异常保存在主异常的 `getSuppressed()` 中。若业务正常执行，关闭时首次抛出的异常就会成为主异常。

### 5. 为什么 close() 可以不写 throws Exception？

AutoCloseable 的 close 方法允许抛出 Exception。实现类可以缩小或取消受检异常声明。本题 close 只负责打印，调用者也就无需额外处理关闭时的受检异常。

### 6. 捕获转账异常后，已扣的余额会自动恢复吗？

不会。catch 负责处理异常。已执行的赋值仍然有效，因此需要在修改前完成相关校验，或使用能够回滚的事务机制。