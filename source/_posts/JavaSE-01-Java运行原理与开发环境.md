---
title: Java SE 第1章
date: 2026-12-24 14:38:00
categories:
  - 技术
  - Java SE
tags:
  - Java SE
---
# Java SE 第 01 章｜Java 运行原理与开发环境

> **本章核心**　用 `javac` 把源代码编译为字节码，再用 `java` 启动 JVM 执行程序。不同平台的 JVM 实现负责适配各自的操作系统和处理器，因此同一份字节码可以在多个平台运行。

## 1.1 Java SE 学什么

Java SE（Java 平台标准版）涵盖 Java 语言和标准类库。后端代码中的字符串、集合、异常处理、文件读写和多线程都属于这一阶段的学习内容。

| 名称 | 中文含义 | 主要用途 |
| --- | --- | --- |
| Java SE | Java 标准版 | 编写 Java 程序所需的语言基础与通用类库 |
| Java EE | Java 企业版 | 企业应用开发规范，后来发展为 Jakarta EE |
| Java ME | Java 微型版 | 面向嵌入式及资源受限设备 |

## 1.2 从源代码到程序运行

以本章的 `HelloWorld` 类为例，按执行顺序看三个阶段。

| 阶段 | 谁在工作 | 发生了什么 |
| --- | --- | --- |
| 编写 | 开发者 | 在 `HelloWorld.java` 中编写源代码 |
| 编译 | `javac` 编译器 | 检查语法和类型，生成包含字节码的 `HelloWorld.class` |
| 运行 | `java` 启动器与 JVM | 启动 JVM，加载类，从 `main` 方法开始执行程序 |

**字节码** 是 JVM 可以执行的指令。**机器码** 是 CPU 可以直接执行的指令。区分两者，就能解释 Java 的跨平台能力和 JIT 的作用。

### 为什么同一份字节码可以跨平台运行

以一台 Windows 开发机和一台 Linux 服务器为例。用 JDK 17 编译好程序后，可以将同一份字节码交给两台机器各自兼容的 Java 运行环境。开发者无需为这两个系统分别编译一份 Java 源代码。

跨平台有前提。目标 JVM 要支持该字节码版本，程序依赖的类库也要齐全。如果代码写死了 Windows 盘符路径，或者依赖某个平台专用的本地库，换到 Linux 后仍可能出错。

## 1.3 JVM、JRE 和 JDK

| 缩写 | 中文含义 | 主要职责 |
| --- | --- | --- |
| JVM | Java 虚拟机 | 加载类、执行字节码、管理内存和回收垃圾 |
| JRE | Java 运行时环境 | 提供 JVM、标准类库及其他运行组件 |
| JDK | Java 开发工具包 | 提供运行环境，以及编译、打包、调试等开发工具 |

按功能记忆，**JRE = JVM + 标准类库等运行组件**，**JDK = 运行环境 + 开发工具**。现代 JDK 的安装目录中未必有单独的 `jre` 文件夹。

### 易错点｜只运行别人编译好的程序，有 JVM 就够了吗？

还需要程序用到的类库和其他运行组件。看这一行代码。

```java
System.out.println("Hello Java!");
```

编译后的 `HelloWorld.class` 中保留了对 `System` 等类的引用。这些标准库类的完整实现由运行环境提供。如果项目还用了第三方库，也要确保运行时能找到它们。

**面试简答**　运行已编译的 Java 程序通常不需要完整的 JDK，需要兼容的 Java 运行环境和程序依赖。自己编写、编译 Java 代码时，安装 JDK 即可。

## 1.4 已经有 javac，为什么还需要 JIT

两次编译的输入、输出和目的都不同。

| 对比项 | javac | JIT |
| --- | --- | --- |
| 含义 | Java 源代码编译器 | 即时编译器 |
| 工作时机 | 本章示例中，启动程序之前 | 程序运行期间 |
| 输入 | Java 源代码 | JVM 选中的热点字节码 |
| 输出 | 包含字节码的 `.class` 文件 | 适合当前处理器的本地机器码 |
| 主要作用 | 生成可由兼容 JVM 执行的字节码 | 减少重复解释执行的开销，提高运行效率 |

以本机使用的 HotSpot JVM 为例，解释器可以直接解释执行字节码。运行过程中，JVM 会收集方法调用和循环执行等信息。对于频繁执行的方法或循环，JIT 可能将其编译为机器码，后续执行就可以利用这些机器码。

这也解释了**预热** 现象。程序刚启动时，部分热点代码尚未完成优化，运行一段时间后执行速度可能提高。

## 1.5 Windows 开发环境速查

本章使用 **Oracle JDK 17 和 IntelliJ IDEA 2025.2.3**。创建项目时可选择 Java、IntelliJ 构建系统及 JDK 17。若 IDEA 未自动识别 JDK，手动选择安装根目录 `D:\Program Files\Java\jdk-17`，选到这一层即可。

在 Windows 命令提示符（CMD）中运行以下命令。

```bat
java -version
javac -version
where.exe java
where.exe javac
```

| 命令 | 检查内容 | 本次结果 |
| --- | --- | --- |
| `java -version` | 当前终端使用的 Java 运行环境 | Java 17 LTS，HotSpot 64 位虚拟机 |
| `javac -version` | 当前终端使用的编译器 | javac 17 |
| `where.exe java` | 可找到的 Java 启动器路径 | Oracle 的 javapath 和 JDK 的 bin 目录 |
| `where.exe javac` | 可找到的 Java 编译器路径 | Oracle 的 javapath 和 JDK 的 bin 目录 |

**为什么查到两条路径？** Oracle 的 `javapath` 通常提供指向 Java 工具的链接，JDK 的 `bin` 目录也包含这些工具。两条路径不足以证明安装了两个不同版本。遇到版本不一致时，分别核对终端的命令搜索顺序和 IDEA 的项目 JDK 设置。

## 1.6 第一个 Java 程序

在项目的 `src` 下创建包 `chapter01`，再创建类 `HelloWorld`。文件相对路径为 `src/chapter01/HelloWorld.java`。

```java
package chapter01;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World!");
        System.out.println("Hello Java!");
    }
}
```

| 代码 | 含义 |
| --- | --- |
| `package chapter01;` | 声明类所属的包，类的完整名称为 `chapter01.HelloWorld` |
| `public class HelloWorld` | 定义公共类，源文件名应为 `HelloWorld.java` |
| `public` | 允许外部访问该方法 |
| `static` | 方法属于类，调用时无需先创建 `HelloWorld` 对象 |
| `void` | 方法不返回值 |
| `main` | 本例中的程序入口方法名 |
| `String[] args` | 用字符串数组接收命令行参数，`args` 是参数名 |
| `System.out.println(...)` | 向标准输出打印内容并换行 |

### 运行方式一｜在 IDEA 中运行

点击 `main` 左侧的绿色三角形，选择运行。Windows 默认快捷键下，输入 `psvm` 后按 Tab 可生成主方法，输入 `sout` 后按 Tab 可生成输出语句。

### 运行方式二｜手动编译和运行

在包含 `src` 文件夹的**项目根目录**打开 CMD，依次执行以下两条命令。

```bat
javac -d out src/chapter01/HelloWorld.java
java -cp out chapter01.HelloWorld
```

1. `-d out` 指定编译输出目录。编译器按照包名生成 `out/chapter01/HelloWorld.class`。
2. `-cp out` 把 `out` 设为类路径的根目录。JVM 从这里按完整类名查找要运行的类。

两种方式的预期输出相同。

```text
Hello World!
Hello Java!
```

> **容易混淆**　编译时传入源文件路径，运行已编译的类时传入完整类名。这里声明了 `package chapter01;`，因此运行命令中要写 `chapter01.HelloWorld`，并省略 `.class` 后缀。

**动手验证**　把源码中的第二行输出改为 `Hello JDK 17!`，保存后先只执行第二条命令。若没有重新编译，仍会看到旧输出。再按顺序执行两条命令，输出才会更新。这个实验能直观看到源文件和字节码文件的区别。

## 1.7 面试自测

先尝试口述，每题用一两句话说明原因，再对照答案。

1. 为什么同一份 Java 字节码能在 Windows 和 Linux 上运行？不同平台为什么还需要各自的 JVM 实现？
2. 在命令行中，`javac` 和 `java` 分别做了什么？
3. 运行已经编译好的 Java 程序，需要安装完整的 JDK 吗？只有 JVM 够不够？
4. 源代码已经用 `javac` 编译过了，为什么运行时还需要 JIT 即时编译器？

### 参考答案

1. 字节码遵循统一的 JVM 规范。各平台的 JVM 实现负责适配本地系统和处理器，因此同一份字节码可以在兼容的运行环境中执行。
2. 在本章的两步流程中，`javac` 将源文件编译为字节码，`java` 启动 JVM 并运行指定的类。
3. 仅有 JVM 通常不够。运行程序还需要标准类库等运行组件，以及应用依赖的第三方库。只运行程序通常无需完整 JDK。
4. `javac` 生成平台无关的字节码。JIT 在运行时利用实际执行信息，把热点代码编译为本地机器码，减少反复解释执行的开销。
