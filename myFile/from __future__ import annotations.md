# Python 学习笔记：from __future__ import annotations

## 一、基本介绍

```python
from __future__ import annotations
```

这行代码主要在**使用类型注解，并且类型之间存在前后引用关系**时使用。

它的作用是延迟类型注解的求值，避免参数类型或返回值类型尚未定义时产生 `NameError` 错误。

下面按照 KamaClaude 项目使用的 Python 3.12 进行讲解。

---

## 二、函数引用了后面才定义的类

这是最容易理解的一种情况。

### 2.1 不使用：会报错

```python
def create_dog() -> Dog:
    return Dog()


class Dog:
    pass
```

运行后会报错：

```text
NameError: name 'Dog' is not defined
```

因为 Python 在定义 `create_dog()` 函数时，需要知道返回值类型 `Dog` 是什么，但是此时 `Dog` 还没有定义。

### 2.2 使用：正常运行

```python
from __future__ import annotations


def create_dog() -> Dog:
    return Dog()


class Dog:
    pass


create_dog()
```

加入 `from __future__ import annotations` 后，Python 不会立即对 `Dog` 类型注解进行求值，而是先将其保存为字符串。

这里不需要调整函数和类的定义顺序。

当然，也可以直接把 `Dog` 类放在函数前面：

```python
class Dog:
    pass


def create_dog() -> Dog:
    return Dog()


create_dog()
```

这样同样可以正常运行，也不需要使用 `from __future__ import annotations`。

---

## 三、类中的方法引用类自身

这种情况在面向对象编程中非常常见。

例如，我们正在开发一个 Agent。

### 3.1 不使用：会报错

```python
class Agent:

    def get_agent(self) -> Agent:
        return self
```

这里的问题是，Python 还没有完成 `Agent` 类的定义，就遇到了：

```python
-> Agent
```

因此会报错。

### 3.2 使用：正常运行

```python
from __future__ import annotations


class Agent:

    def get_agent(self) -> Agent:
        return self
```

这种情况不是简单调整代码顺序就能解决的，因为类的方法本身就写在类的内部。

不过，也可以通过将类型注解写成字符串的方式解决：

```python
class Agent:

    def get_agent(self) -> "Agent":
        return self
```

加入 `from __future__ import annotations` 后，就不需要手动给这些类型注解添加引号。

---

## 四、两个类相互引用

例如，我们正在开发一个 Agent 系统，其中有两个类：

- `Agent`：智能体。
- `Tool`：智能体使用的工具。

Agent 需要使用 Tool，而 Tool 又需要获取 Agent。

它们的引用关系如下：

```text
+-----------+                 +-----------+
|   Agent   |  ------------>  |   Tool    |
|  智能体   |  <------------  |   工具    |
+-----------+                 +-----------+
```

代码如下：

```python
from __future__ import annotations


class Agent:

    def use_tool(self, tool: Tool):
        print("使用工具")


class Tool:

    def get_agent(self, agent: Agent):
        print("获取智能体")
```

如果不使用延迟类型注解，无论把哪个类放在前面，都会遇到引用尚未定义类型的问题。

使用 `from __future__ import annotations` 就可以避免这种类型注解导致的错误。

注意：这里解决的是类型注解相互引用的问题，而不是 Python 模块之间的循环导入问题。

---

## 五、大型工程中统一使用

回到目前正在学习的 KamaClaude 项目：

```python
from __future__ import annotations

import argparse
import sys


def main() -> None:
    ...
```

这里的返回值类型是 `None`，Python 本身就认识它。

因此，即使删除第一行代码，当前这个文件也可以正常执行命令行功能。

### 为什么作者还要写？

很可能是为了统一整个项目的编码规范。

随着项目越来越复杂，后续可能出现大量自定义类型，以及类型之间的引用关系。

例如：

```python
def create_agent() -> Agent:
    ...


def create_tool() -> Tool:
    ...


def get_config() -> Config:
    ...
```

为了避免类型注解提前求值造成的问题，可以在项目中的 Python 文件开头统一添加：

```python
from __future__ import annotations
```

---

## 六、什么情况下需要使用？

| 使用场景 | 是否有必要 |
| :--- | :--- |
| 普通函数，没有类型注解 | 不需要 |
| 参数类型为 `int`、`str`、`float` | 不需要 |
| 返回值类型为 `None` | 不需要 |
| 引用后面才定义的类 | 建议使用 |
| 类中的方法引用自身类型 | 建议使用 |
| 多个类的类型注解相互引用 | 建议使用 |
| 开发大型 Python 工程 | 可以统一使用 |

---

## 七、在自己的 gs 项目中进行实验

### 7.1 实验目录

```text
gs/
├── pyproject.toml
├── uv.lock
├── src/
│   ├── config.py
│   └── main.py
└── test/
    └── future_test.py
```

创建实验文件：

```bash
cd ~/gs/test

vim future_test.py
```

### 7.2 实验一：不使用延迟类型注解

在 `future_test.py` 中写入以下代码：

```python
def myprint(a: Student):
    print(a.name)


class Student:

    def __init__(self):
        self.name = "张三"


s = Student()
myprint(s)
```

执行：

```bash
uv run python future_test.py
```

在 Python 3.12 中，预期输出：

```text
NameError: name 'Student' is not defined
```

#### 错误原因

Python 执行到：

```python
def myprint(a: Student):
```

此时 `Student` 类还没有定义，因此无法对类型注解进行求值。

### 7.3 实验二：使用延迟类型注解

在代码第一行添加：

```python
from __future__ import annotations
```

完整代码如下：

```python
from __future__ import annotations


def myprint(a: Student):
    print(a.name)


class Student:

    def __init__(self):
        self.name = "张三"


s = Student()
myprint(s)
```

再次执行：

```bash
uv run python future_test.py
```

预期输出：

```text
张三
```

注意，我们没有改变函数，也没有改变类的定义顺序，只增加了一行代码。

### 7.4 实验结果对比

| 对比内容 | 不使用 annotations | 使用 annotations |
| :--- | :--- | :--- |
| 是否立即解析类型注解 | 是 | 否 |
| 类型尚未定义时能否正常定义函数 | 否 | 能 |
| 是否需要调整类的定义顺序 | 可能需要 | 不需要 |
| 是否影响函数内部的执行逻辑 | 否 | 否 |
| 实验结果 | NameError | 正常输出 |

---

## 八、工作原理

假设存在以下代码：

```python
def main() -> Dog:
    return Dog()


class Dog:
    pass


main()
```

其中有两个 `Dog`：

```python
def main() -> Dog:    # 类型注解
    return Dog()      # 实际执行的代码
```

这两个 `Dog` 的处理时机不同。

### 不使用 annotations

```text
定义 main() 函数
        |
        v
立即解析返回值类型 Dog
        |
        v
Dog 类尚未定义
        |
        v
NameError 报错
        |
        v
程序终止
```

### 使用 annotations

```text
定义 main() 函数
        |
        v
将 Dog 类型注解保存为字符串
        |
        v
继续执行并定义 Dog 类
        |
        v
调用 main() 函数
        |
        v
执行 return Dog()
        |
        v
程序正常运行
```

---

## 九、注意事项

`from __future__ import annotations` 只影响类型注解，不影响函数内部实际执行的代码。

例如：

```python
from __future__ import annotations


def main() -> Dog:
    return Dog()


main()


class Dog:
    pass
```

这段代码仍然会报错。

因为虽然返回值类型注解不再立即求值，但是在调用 `main()` 函数时，`Dog` 类还没有定义。

因此，执行 `return Dog()` 时仍然会产生 `NameError`。

它不能解决以下问题：

- 普通变量未定义。
- 调用尚未定义的函数。
- 创建尚未定义的类的对象。
- Python 模块之间的循环导入。
- 实际运行代码中的类型错误。

---

## 十、学习总结

```python
from __future__ import annotations
```

主要作用：

1. 延迟类型注解的求值。
2. 避免参数类型尚未定义导致报错。
3. 避免返回值类型尚未定义导致报错。
4. 方便实现类自身引用。
5. 方便实现多个类之间的类型相互引用。
6. 统一大型 Python 工程的类型注解风格。

### 自己的理解

当函数的参数类型或返回值类型已经在代码中编写，
但是位于当前函数定义的后面，Python 在定义函数时
可能因为找不到对应的类型而报错。

加入 `from __future__ import annotations` 后，
Python 不会立即对这些类型注解进行求值，
从而避免此类错误。

### 推荐代码注释

```python
# 延迟类型注解的求值，避免参数类型或返回值类型
# 因为在函数定义之后才定义而导致 NameError 报错。
# 只影响类型注解，不影响函数内部实际执行的代码。
from __future__ import annotations
```

> 核心思想：类型注解先保存下来，不需要在定义函数时立即求值。
