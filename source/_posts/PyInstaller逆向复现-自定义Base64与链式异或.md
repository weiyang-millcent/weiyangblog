---
title: "re学习记录"
date: 2026-10-18
categories: ["逆向工程"]
tags: ["CTF", "PyInstaller", "Python", "PyLingual", "Base64", "异或"]
description: "从 PyInstaller 解包和 Python 字节码反编译入手，逐步还原自定义 Base64 字符表与链式异或，并对照原代码编写解密脚本。"
cover: /imgs/20261018-cover-re-learning.jpg
password: "8888"
abstract: 本文已设置访问密码，请输入密码后查看完整题解。
message: 请输入访问密码后查看本文。
wrong_pass_message: 密码错误，请重新输入。
toc: true
comments: true
---

## 题目信息

- 附件：`challenge (1).exe`
- 类型：Windows 程序逆向、Python 字节码分析
- 涉及知识：PyInstaller 解包、Python 反编译、自定义 Base64、链式异或

本题把花括号里的内容先进行链式异或，再进行标准 Base64 编码，最后按自定义字符表替换字符，与固定的 `TARGET` 比较。逆向时按相反顺序恢复即可。

<!-- more -->

## 一、提取 Python 字节码

分析附件，可以找到 `python312.dll` 和 PyInstaller 相关字符串，判断它是使用 PyInstaller 打包的 Python 3.12 程序。

使用 [pyinstxtractor-ng](https://github.com/pyinstxtractor/pyinstxtractor-ng/releases/latest) 的 Windows 免安装版进行解包。将题目文件拖到 `pyinstxtractor-ng.exe` 图标上，也可以在 PowerShell 中运行：

```powershell
.\pyinstxtractor-ng.exe '.\challenge (1).exe'
```

该工具的免安装版不需要本机配置与题目相同版本的 Python。解包完成后生成 `challenge (1).exe_extracted` 文件夹。

![使用 pyinstxtractor-ng 提取出题目文件夹](/imgs/20261018-pyinstaller-chain/01-pyinstaller-extraction.png)

在目录中找到 `challenge.pyc`。它是题目的主要逻辑；`pyiboot01_bootstrap.pyc`、`pyimod*.pyc` 等文件主要与打包运行环境有关。

## 二、反编译 challenge.pyc

将 `challenge.pyc` 上传到 [PyLingual](https://pylingual.io/) 进行反编译，得到如下代码：

![PyLingual 反编译 challenge.pyc 成功](/imgs/20261018-pyinstaller-chain/02-pylingual-decompilation.png)

```python
# Decompiled with PyLingual (https://pylingual.io)
# Internal filename: 'challenge.py'
# Bytecode version: 3.12.0rc2 (3531)
# Source timestamp: 1970-01-01 00:00:00 UTC (0)

import base64

CUSTOM = 'QWERTYUIOPASDFGHJKLZXCVBNMabcdefghijklmnopqrstuvwxyz9876543210+/'
TARGET = 'c6dsfE1hUxXMBm0oGLNmDJFCJn1sPjdv'
KEY = b'm4nb0key'
INITIAL = 109


def chain(data):
    out = bytearray()
    prev = INITIAL
    for i, value in enumerate(data):
        value ^= KEY[i % len(KEY)] ^ prev
        out.append(value)
        prev = value
    return bytes(out)


def encode(data):
    normal = base64.b64encode(data).decode()
    return normal.translate(str.maketrans('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/', CUSTOM))


def check(text):
    return len(text) == 30 and text.startswith('flag{') and text.endswith('}') and (encode(chain(text[5:(-1)].encode())) == TARGET)


def main():
    text = input('Shift handoff passphrase: ').strip()
    print('Handoff accepted. Source incident filed separately.' if check(text) else 'It still runs, so the cat says nothing is missing.')


if __name__ == '__main__':
    main()
```

下面从输入校验开始，确定各个变换的作用。

## 三、分析输入格式与校验顺序

`check()` 中有四个条件：

```python
len(text) == 30
text.startswith('flag{')
text.endswith('}')
encode(chain(text[5:-1].encode())) == TARGET
```

含义分别是：

1. 完整输入必须有 30 个字符。
2. 开头必须是 `flag{`。
3. 结尾必须是 `}`。
4. 内部内容经过变换后，必须等于 `TARGET`。

`text[5:-1]` 是字符串切片：从索引 5 开始取，一直取到最后一个字符之前，因此会去掉 `flag{` 和 `}`。`.encode()` 将内部字符串转换为字节，供后面的异或运算使用。

本题恢复出的内容都是 ASCII 字符，所以内部 24 个字符对应 24 个字节：

```text
30 - len("flag{") - len("}") = 24
```

正向变换一共有三步：

```text
内部内容的字节
    ↓ ① 链式异或：chain()
异或密文
    ↓ ② 标准 Base64 编码
标准 Base64 文本
    ↓ ③ STANDARD → CUSTOM 字符替换
最终结果，与 TARGET 比较
```

其中第②③步都在 `encode()` 函数中完成。

## 四、逆向自定义 Base64

### 1. 字符表替换的含义

原程序先执行：

```python
normal = base64.b64encode(data).decode()
```

`b64encode()` 将字节编码成 Base64，返回字节类型；随后 `.decode()` 将它转换为文本字符串。

再执行：

```python
normal.translate(str.maketrans(STANDARD, CUSTOM))
```

这里使用的两张字符表是：

```python
STANDARD = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
CUSTOM = "QWERTYUIOPASDFGHJKLZXCVBNMabcdefghijklmnopqrstuvwxyz9876543210+/"
```

`str.maketrans(a, b)` 将两个字符串相同位置的字符建立替换关系，`translate()` 再按照该关系替换字符串中的字符。

| 位置 | 标准字符 | 自定义字符 | 加密方向 | 解密方向 |
| --- | --- | --- | --- | --- |
| 0 | A | Q | A → Q | Q → A |
| 1 | B | W | B → W | W → B |
| 2 | C | E | C → E | E → C |
| 52 | 0 | 9 | 0 → 9 | 9 → 0 |

因此，解密时先反向替换，再进行标准 Base64 解码：

```python
normal = TARGET.translate(str.maketrans(CUSTOM, STANDARD))
cipher = base64.b64decode(normal)
```

不能用两次普通 Base64 解码代替这两步，因为这里是字符表发生了变化，并不是连续进行了两次 Base64 编码。

### 2. 中间结果

反向字符替换后的标准 Base64 文本为：

```text
c3dsfC8hGxUZXm9oOSYmMQNVQn8sJjdv
```

解码后的密文共有 24 个字节，十六进制表示为：

```text
73 77 6c 7c 2f 21 1b 15 19 5e 6f 68
39 26 26 31 03 55 42 7f 2c 26 37 6f
```

这只是撤销了 `encode()`，还需要继续撤销 `chain()` 中的异或。

## 五、用下标还原链式异或

### 1. 每个量的含义

为方便说明，统一使用下标表示各个字节：

| 写法 | 含义 |
| --- | --- |
| `i` | 当前字节的位置，从 0 开始 |
| `plain[i]` | 当前明文字节 |
| `cipher[i]` | 当前密文字节 |
| `cipher[i - 1]` | 前一个密文字节，仅在 `i > 0` 时使用 |
| `KEY` | 密钥 `b"m4nb0key"`，长度为 8 个字节 |
| `KEY[i % len(KEY)]` | 当前使用的密钥字节，循环使用密钥 |
| `INITIAL` | 第一个字节使用的初始值，等于 109，即 `0x6d` |

`%` 是取余运算。由于密钥长度是 8，`i % 8` 会循环产生 `0～7`，使密钥可以重复使用。

### 2. 加密公式

原代码的核心是：

```python
value ^= KEY[i % len(KEY)] ^ prev
out.append(value)
prev = value
```

`^` 表示按位异或，`^=` 是赋值简写。第一行等价于：

```python
value = value ^ KEY[i % len(KEY)] ^ prev
```

执行完后，`value` 已经从明文字节变成密文字节。因此，后面的 `prev = value` 保存的是本轮密文。

改成下标形式，首字节和后续字节分别为：

```python
cipher[0] = plain[0] ^ KEY[0] ^ INITIAL

# i > 0
cipher[i] = plain[i] ^ KEY[i % len(KEY)] ^ cipher[i - 1]
```

### 3. 解密公式

异或满足：

```text
x ^ k ^ k = x
```

所以两边再次异或相同的密钥和前一个密文，就能恢复明文：

```python
plain[0] = cipher[0] ^ KEY[0] ^ INITIAL

# i > 0
plain[i] = cipher[i] ^ KEY[i % len(KEY)] ^ cipher[i - 1]
```

注意，解密时仍然使用 `cipher[i - 1]`，不能换成 `plain[i - 1]`。

### 4. 手算前两个字节

第一个密文字节是 `0x73`，密钥首字节 `m` 是 `0x6d`，初始值 109 也是 `0x6d`：

```text
plain[0] = 0x73 ^ 0x6d ^ 0x6d
         = 0x73
         = 's'
```

第二个密文字节是 `0x77`，密钥第二个字节 `4` 是 `0x34`，前一个密文字节是 `0x73`：

```text
plain[1] = 0x77 ^ 0x34 ^ 0x73
         = 0x30
         = '0'
```

依次处理剩余位置，即可恢复全部内部内容。

## 六、完整解密脚本

脚本仅保留解密与输出，不额外包装函数或加入校验代码；异或部分使用 `[i]` 下标写法。

```python
import base64

STANDARD = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
CUSTOM = "QWERTYUIOPASDFGHJKLZXCVBNMabcdefghijklmnopqrstuvwxyz9876543210+/"
TARGET = "c6dsfE1hUxXMBm0oGLNmDJFCJn1sPjdv"
KEY = b"m4nb0key"

cipher = base64.b64decode(TARGET.translate(str.maketrans(CUSTOM, STANDARD)))
plain = bytearray(len(cipher))
for i in range(len(cipher)):
    plain[i] = cipher[i] ^ KEY[i % len(KEY)] ^ (109 if i == 0 else cipher[i - 1])

print(plain.decode())
```

其中：

- `bytearray(len(cipher))` 创建与密文等长的可修改字节容器，便于对 `plain[i]` 赋值。
- `range(len(cipher))` 依次提供索引 `0～23`。
- `109 if i == 0 else cipher[i - 1]` 表示：首字节使用 109，后续字节使用前一个密文。
- `plain.decode()` 将恢复出的字节转换为文本；脚本只打印内部内容。

运行结果：

```text
s0urce_was_eaten_by_cat!
```

原解题记录中，将完整 flag 传入反编译代码中的 `check()` 函数得到 `True`。本次博客整理也根据文中的常量复算了字符表还原和链式异或结果，确认内部内容为 24 字节；未重新运行原始 EXE。

## 七、Flag

根据原程序要求的 `flag{...}` 格式，补上外壳：

```text
flag{s0urce_was_eaten_by_cat!}
```

