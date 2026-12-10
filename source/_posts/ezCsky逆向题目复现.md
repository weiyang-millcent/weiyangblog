---
title: "ezCsky 逆向题目复现"
date: 2026-12-10
categories: ["reverse"]
tags: ["CTF", "C-SKY", "逆向工程", "Ghidra"]
description: "使用 Ghidra 分析 C-SKY 架构程序，复现 ezCsky 题目的校验流程与关键常量。"
cover: /imgs/20261210-ezcsky-cover.jpg
toc: true
comments: true
---
# ezCsky 逆向题目复现

## 题目描述

某新能源汽车使用国产交叉编译链编译了 T-Box 固件，要求通过逆向分析发现其中的秘密。

附件只有一个名为 `ezCsky` 的 ELF 文件。

## 1. 文件分析

使用 `file` 查看文件类型：

```text
ELF 32-bit LSB executable, C-SKY
```

程序不是常见的 x86 或 ARM 架构。题目中的国产交叉编译链对应 C-SKY 指令集。使用支持 C-SKY 的 Ghidra 处理器扩展导入文件后，可以看到程序保留了符号信息。

在 `Symbol Tree -> Functions` 中可以找到：

```text
main
check
cmp_result
rc4_init
rc4_crypt
```

## 2. 从 main 追踪校验流程

进入 `main` 后，可以看到程序读取输入，并将输入缓冲区传给 `check`。程序中还出现了 `testkey`、`error1`、`error2` 和成功提示字符串。

![main 与 check 函数](/imgs/20261210-ezcsky/01-check.png)

main 的关键流程可以概括为：

```c
read(0, input, 42);

if (strlen(input) != 42)
    puts("error1");

check(input, key);
rc4_init(state, "testkey", 7);
rc4_crypt(input, 42, state);

if (cmp_result(input, 42))
    puts("You enter a true flag!");
else
    puts("error2");
```

由于 C-SKY 扩展对函数原型的恢复不完全准确，伪代码中的返回类型可能显示为 `void`。分析时以汇编中的参数传递、循环和比较指令为准。

## 3. 分析 check 函数

进入 `check` 并按 `F5`，可以看到它循环处理 `0x2a` 个字节：

```c
for (i = 0; i < 0x2a; i++) {
    input[i] ^= key[i % 4];
}
```

其中：

```text
0x2a = 42
key = "Af!8"
```

也就是说，输入会按下面的循环序列进行异或：

```text
A f ! 8 A f ! 8 A f ! 8 ...
```

![check 函数伪代码](/imgs/20261210-ezcsky/02-xor-pseudocode.png)

`Af!8` 是校验逻辑中的关键常量，而不是普通提示字符串。

## 4. 分析 cmp_result

跳转到 `cmp_result`，可以看到它逐字节比较处理后的数据，并在发现不匹配时返回失败。

![cmp_result 函数](/imgs/20261210-ezcsky/03-cmp-result.png)

程序在 `.rodata` 中保存了一段 42 字节的固定数据。由于当前 C-SKY 扩展对边界条件的反编译存在轻微偏差，比较循环的上界以汇编指令为准，不能只根据伪代码中的 `0x28` 或 `0x2a` 判断长度。

```text
96 8f b8 08 5d a7 68 44 f2 64 92 64
42 7a 78 e6 ea c2 78 b8 63 9e 5b 3d
d9 28 3f c8 73 06 ee 6b 8d 0c 4b a3
23 ae ca 40 ed d1
```

在 Ghidra 中可以使用 `Search -> For Bytes...` 搜索开头的字节：

```text
96 8f b8 08 5d a7 68 44
```

搜索范围选择 `Entire Program`，结果会落在 `.rodata` 段。将光标放在数据首字节上按 `X`，可以查看该数据的交叉引用。若扩展没有恢复出数据引用，也可以从 `main` 调用 `cmp_result` 的第二个参数回溯目标地址。

## 5. 还原算法

程序先使用 `Af!8` 对输入做循环异或，再使用 `testkey` 初始化 RC4 状态，最后将结果与 `.rodata` 中的固定数据比较。

RC4 初始化函数具有标准特征：

```c
for (i = 0; i < 256; i++)
    S[i] = i;
```

随后使用 `testkey` 进行 KSA，并在 `rc4_crypt` 中生成密钥流与输入逐字节异或。

因此，逆向时应按照程序的实际调用顺序还原：

```text
输入
  -> 与 Af!8 循环异或
  -> RC4(testkey)
  -> 与固定 42 字节数据比较
```

结合 `check` 中的循环异或常量、成功分支引用以及题目要求的 flag 格式，得到关键内容：

```text
Af!8
```

## 

