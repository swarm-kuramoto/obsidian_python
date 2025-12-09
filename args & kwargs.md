`*args`允许函数接受任意数量的非关键字参数，而`**kwargs`允许接受任意数量的关键字参数。

这意味着开发者可以定义可接受不同长度参数列表的函数，无需提前知道会传递多少参数，也无需定义所有可能使用的参数。

args代表任意数目的无名参数，它本质上是一个元组，例如，(1, 2, 3, 4)。

---

`*args`是元组数据结构，使得函数在调用时能够接受任意数量的位置参数。

`**kwargs`确保使用它定义的函数能够接收多个键值对作为参数，如果要传递字典作为参数，则需要使用两个前置的星号`**`进行解包


`*args` allows for any number of optional **positional** arguments (parameters), which will be assigned to a **tuple** named `args`.

`**kwargs` allows for any number of optional **keyword** arguments (parameters), which will be in a **dict** named `kwargs`.

--------------------------------------------------------------------------------------------------

### 查看系统中Python安装路径

在Windows系统cmd中使用 where python 指令
```
C:\Users\30205\Desktop>where python
D:\Tools\Anaconda\python.exe
C:\Users\30205\AppData\Local\Microsoft\WindowsApps\python.exe
```

