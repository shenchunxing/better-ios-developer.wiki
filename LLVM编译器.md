
1.传统编译器设计
=========

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/ff3cd23a-507b-4a77-8cff-8286caf848a1)

1.1编译器前端
--------

编译器前端的任务是**解析源代码**。它会进行词法分析、语法分析、语义分析、检查代码中是否存在错误，然后构建**抽象语法树**（Abstract Syntax Tree ，缩写为 **AST**），然后成成**中间代码（** Intermediate Representation,缩写为**IR）。**

1.2优化器
------

优化器负责各种优化，**缩小包的体积**（剥离符号 **）** 、**改善代码的运行时间（** 消除冗余计算、减少指针跳转次数等）。

1.3后端,代码生成器
-----------

后端将代码映射到目标指令集，生成**机器语言**，并且进行机器相关的代码优化。

由于传统的编译器(如GCC) 是为**整体的应用程序设计**的，**不支持多种语言**或者**多种硬件架构**，所以他们的用途收到了很大的限制。

2.LLVM的设计
=========

**LLVM** 是编译器的架构系统，**C++** 编写而成的。用于优化以任意语言编写的程序的**编译时间(compile-time)、连接时间(link-time)、运行时间(run-time)、空闲时间 (idle-time)**。

**LLVM**设计中最重要的设计是使用了通用的代码表示形式(**IR)，** 在需要支持一种**新的语言**时 **，** 只需要再编写一个可以**产生IR的** **独立** **前端；** 需要支持一种**新的硬件架构**时 **，** 只需要再编写一个**可以接收IR的** **独立后端** **。**

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/241257c8-7574-4c7c-be16-c68d00783fad)

3.Clang
=======

`Clang` 是一个由 `Apple` 主动编写，是LLVM项目中的一个子项目。基于 `LLVM` 的轻量级编译器，之初是为了替代**GCC，提供更快的编译速度。他是负责编译**`C、C++、OC`语言的编译器 。 

3.1 编译流程
--------

可以通过下面的命令打印源码的编译过程：

 `clang -ccc-print-phases main.m` 

打印结果如下：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/49c8a767-8ec1-4bb5-885b-a34b96f06c8f)

**整个过程中，没有明确指出优化器，是因为优化已经分布在前后端里面了。**

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/9a2411b4-e305-4fd0-a29b-e825692c1d4d)

接下来对每个步骤，详细分析：

### 0: 输入源文件：

找到源文件

### 1：预处理阶段：

执行预处理指令，包括进行宏替换、头文件的导入、条件编译，产生新的源码给到编译器.可以通过命令`clang -E main.m`，看到执行预处理指令后的代码。

### 2：编译阶段 -> IR(.ll) 或者 bitcode(.bc)文件：

**进行词法分析、语法分析、语义分析、检测语法是否正确、生成AST、生成IR（bitcode）**

#### 2.1 词法分析: 

预处理完成后，进行**词法分析**，将代码分隔成一个个的**Token**及标明其所在的**行数和列数**，包括关键字、类名、方法名、变量名、括号、运算符等

使用下面的命令，可以看到词法分析后的结果：
```
clang -fmodules -fsyntax-only -Xclang -dump-tokens main.m
```
![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/1a7df4b8-bcb4-49ee-9032-2b5db222395a)

#### 2.2语法分析

词法分析后，是**语法分析**，它的任务是**验证源程序的语法结构的正确性**，在词法分析的基础上，将单词组合成各类语法短语，如语句、表达式等。然后将所有节点组成抽象语法树（AST）。

通过下面的命令，可以查看语法分析后的结果：

```
clang -fmodules -fsyntax-only -Xclang -ast-dump main.m
// 如果导入头文件找不到，可以指定SDK
clang -isysroot sdk路径 -fmodules -fsyntax-only -Xclang -ast-dump main.m
```
![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/b4caba02-2fc2-466d-a189-371d8ead7634)

#### 2.3 生成IR

将**语法树**自顶向下遍历逐步**翻译成LLVM IR**。OC 代码在这一步会进行**运行时**的处理，比如 **分类属性的合成、ARC处理等**

通过下面的命令可以生成  **.ll** **的文本文件**，查看**IR代码：**

 `clang -S -fobjc-arc -emit-llvm main.m` 

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/aa26411b-3b3b-40f6-9041-e81ed07b63e2)

**上面IR代码的意思是**：

1.  test 方法，输入两个参数 %0， %1
2.  创建两个变量 %3，%4

3.  将%0的数据写入到%3中，将%1的数据写入到%4中
4.  读取%3的数据并赋值给%5，读取%4的数据并赋值给%6

5.  将%5 加上 %6的结果赋值给%7
6.  将%7 加上 3 的结果赋值给%8

7.  返回%8

#### IR 优化

在上面的IR代码中，可以看到，通过一点一点翻译语法树，生成的IR代码，看起来有点蠢，其实是可以优化的。

**IR优化等级从低到高分别是：** **\-O0 -O1 -O2 -O3 -Os -Ofast -Oz**

可以使用**命令**进行**优化**:

```
clang -Os -S -fobjc-arc -emit-llvm main.m -o main.ll
```

也可以在 **xcode** 中**设置**：target -> build Setting -> **Optimization Level**

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/fb19aaec-d910-49fb-9e42-b4f72c3017e3)

我们看一下**Os级别**优化后的代码：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/7569ada3-9a37-409b-b8b5-30ae5dd0fae9)

**上面IR代码的意思是**：

1.  将%0 加上 3 结果赋值给%3
2.  将%3加上%1的结果赋值给%4

3.  返回%4

**优化后的IR代码，更加的简洁明了了！**

#### bitcode

xcode7之后，如果开启了bitcode, 苹果会**对IR文件**做进一步的**优化** **生成.bc 文件**的中间代码。

```
clang -emit-llvm -c main.ll -o main.bc
```

### 3：后端阶段->汇编文件(.s)：

后端将接收到的 IR 结构化成不同的处理对象，并将其处理过程实现为一个个的Pass类型。通过处理 Pass ，来完成对IR的转换、分析和优化。然后生成汇编代码。
```
// bitcode -> .s 
clang -S -fobjc-arc main.bc -o main.s
// IR -> .s 
clang -S -fobjc-arc main.ll -o main.s
// 也可以对汇编代码进行优化
clang -Os -S -fobjc-arc main.ll -o main.s
```
![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/be819ce8-24c7-4bba-981d-2f02ca093614)

### 4：汇编阶段->生成目标文件(.o)：

汇编器将汇编代码转换成机器码，生成一个个的目标文件的Mach-O文件

命令如下：
```
clang -fmodules -c main.s -o main.o
```

通过 nm 的命令，查看main.o的mach-O文件的符号

```
xcrun nm -nm main.o
```

打印结果如下：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/eb525c91-2b5b-4308-abde-0a1c81aba09f)

可以看到执行命令时，报了一个错：**没找到外部的 \_printf 的符号。** 􏰋􏵘􏵙􏰆因为这个函数是在外部引入的，这里需要把**使用到的其他的库也** **链接过来**，才能不报错􏰱。

### 5：链接阶段-> 可执行的Mach-O文件：

将一个个的目标文件链接到一起，并且**链接需要的动态库(.dylib)和静态库(.a)** ，生成**可执行文件 -（Mach-O）文件。**

命令如下：

```
clang main.o -o main
```
![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/9972f3bf-2589-46d6-b0da-e8f0c9360bc0)

可以看到打印结果中依然显示没有找到外部符号 printf , 但是后面多了（from libsystem）。**指明\_printf 所在的库是** **libsystem。** 这是因为**libsystem动态库，** 需要在**运行时动态绑定** **。** 目前这个文件已经是一个**正确的可执行文件**了。

使用如下命令执行：

```
./main
```

执行结果：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/8f15bf8f-742e-4b3a-8cbd-4ef11f7b3e31)

### 6：绑定硬件架构：

**根据x86\_64硬件架构生成对应的可执行文件** **（Mach-O）**

### 总结编译流程

#### 1\. 各阶段使用的命令：
```
//// ====== 前端 开始=====
// 1. 词法分析
clang -fmodules -fsyntax-only -Xclang -dump-tokens main.m
// 2. 语法分析
clang -fmodules -fsyntax-only -Xclang -ast-dump main.m
// 3. 生成IR文件
clang -S -fobjc-arc -emit-llvm main.m
// 3.1 指定优化级别生成IR文件
clang -Os -S -fobjc-arc -emit-llvm main.m -o main.ll
// 3.2 （根据编译器设置） 生成bitcode 文件
clang -emit-llvm -c main.ll -o main.bc
//// ====== 后端 开始=====
// 1. 生成汇编文件
// bitcode -> .s 
clang -S -fobjc-arc main.bc -o main.s
// IR -> .s 
clang -S -fobjc-arc main.ll -o main.s
// 指定优化级别生成汇编文件
clang -Os -S -fobjc-arc main.ll -o main.s
// 2. 生成目标Mach-O文件
clang -fmodules -c main.s -o main.o
// 2.1 查看Mach-O文件
xcrun nm -nm main.o
// 3. 生成可执行Mach-O文件
clang main.o -o main
//// ====== 执行 开始=====
// 4. 执行可执行Mach-O文件
./main
```

#### 2\. 各个阶段生成的文件类型：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/19642296-6850-4566-85dc-04f916b43547)

3.编译流程图示：

![image](https://github.com/shenchunxing/better-ios-developer/assets/13939220/36e43772-f42a-4d44-9b5d-2c1f9772b119)

3.2 OC 生成C++文件
--------------

*   **功能：** 可以把 `OC`  文件编译成 `C++`文件。 例如 `main.m`  编译成 `main.cpp`  文件，用来更好的查看代码的底层结构及实现逻辑，便于了解底层原理。
*   **编译方式：** 在终端中进入需要编译的文件所在目录，执行文件编译命令：
```
//1、将 main.m 编译成 main.cpp
clang -rewrite-objc main.m -o main.cpp
//2、将 ViewController.m 编译成  ViewController.cpp
clang -rewrite-objc -fobjc-arc -fobjc-runtime=ios-13.0.0 -isysroot / /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator13.7.sdk ViewController.m
//以下两种方式是通过指定架构模式的命令行，使用xcode工具 xcrun
//3、模拟器文件编译
- xcrun -sdk iphonesimulator clang -arch arm64 -rewrite-objc main.m -o main-arm64.cpp 
//4、真机文件编译
- xcrun -sdk iphoneos clang -arch arm64 -rewrite-objc main.m -o main- arm64.cpp
```

举个🌰：

```
- (instancetype)init {
    self = [super init];
    if (self) {
       NSLog(@"%@-----%@", [self class], [super        class]);
     }
  return self;
}
```

编译后：

```
static instancetype _I_LGPerson_init(LGPerson * self, SEL _cmd) {
 self = ((LGPerson *(*)(__rw_objc_super *, SEL))(void *)objc_msgSendSuper)((__rw_objc_super){(id)self, (id)class_getSuperclass(objc_getClass("LGPerson"))}, sel_registerName("init"));
 if (self) {
 NSLog((NSString *)&__NSConstantStringImpl__var_folders_86_0y_j3bzj65z6vw6hy1chw_4m0000gp_T_LGPerson_1615a9_mi_0, ((Class (*)(id, SEL))(void *)objc_msgSend)((id)self, sel_registerName("class")), ((Class (*)(__rw_objc_super *, SEL))(void *)objc_msgSendSuper)((__rw_objc_super){(id)self, (id)class_getSuperclass(objc_getClass("LGPerson"))}, sel_registerName("class")));
 }
 return self;
}
```