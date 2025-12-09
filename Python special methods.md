1.  对象初始化和销毁相关的魔术方法：
    
    -   `__new__(cls, ...)`: 创建对象时调用，返回一个新的实例。
    -   `__init__(self, ...)`: 对象初始化时调用，用于设置对象的初始状态。
    -   `__del__(self)`: 对象被销毁时调用，执行清理操作。
	
2.  字符串表示相关的魔术方法：
    
    -   `__str__(self)`: 返回对象的字符串表示形式，可通过`str(obj)`调用。
    -   `__repr__(self)`: 返回对象的“官方”字符串表示形式，可通过`repr(obj)`调用。
    -   `__format__(self, format_spec)`: 定义对象的格式化字符串方式，可通过`format(obj, format_spec)`调用。
	
3.  数值运算相关的魔术方法：
    
    -   `__add__(self, other)`: 定义对象的加法操作，可通过`obj1 + obj2`调用。
    -   `__sub__(self, other)`: 定义对象的减法操作，可通过`obj1 - obj2`调用。
    -   `__mul__(self, other)`: 定义对象的乘法操作，可通过`obj1 * obj2`调用。
    -   `__truediv__(self, other)`: 定义对象的除法操作，可通过`obj1 / obj2`调用。
    -   `__floordiv__(self, other)`: 定义对象的整除操作，可通过`obj1 // obj2`调用。
    -   `__mod__(self, other)`: 定义对象的取模操作，可通过`obj1 % obj2`调用。
    -   `__pow__(self, other[, modulo])`: 定义对象的指数操作，可通过`obj1 ** obj2`调用。
    -   `__divmod__(self, other)`: 定义对象的除法和取模操作，可通过`divmod(obj1, obj2)`调用。
    -   `__radd__(self, other)`: 定义对象在右侧参与加法操作时的行为，可通过`obj + other`调用。
    -   `__iadd__(self, other)`: 定义对象在原地进行加法操作的行为，可通过`obj += other`调用。
	
4.  比较操作相关的魔术方法：
    
    -   `__eq__(self, other)`: 定义对象的相等比较方式，可通过`obj1 == obj2`调用。
    -   `__ne__(self, other)`: 定义对象的不等比较方式，可通过`obj1 != obj2`调用。
    -   `__lt__(self, other)`: 定义对象的小于比较方式，可通过`obj1 < obj2`调用。
    -   `__gt__(self, other)`: 定义对象的大于比较方式，可通过`obj1 > obj2`调用。
    -   `__le__(self, other)`: 定义对象的小于等于比较方式，可通过`obj1 <= obj


```ad-info
在 Python 中，`cls`是一个约定俗成的参数名，通常在类方法（class method）中使用。`cls`代表的是类本身，类似于实例方法中的 `self` 参数，但在类方法中使用的是 `cls`。

当定义一个类方法时，第一个参数通常被命名为 `cls`，它表示调用该方法的类本身，而不是类的实例。通过 `cls` 参数，可以在类方法内部访问类的属性和调用类的其他方法。

以下是一个简单的示例，展示了在类方法中使用 `cls` 参数：

	```python
	class MyClass:
	    class_attr = "Hello"
	
	    @classmethod
	    def class_method(cls):
	        print(cls.class_attr)  # 访问类属性
		    cls.other_method()     # 调用类方法
	
	    @staticmethod
	    def other_method():
	        print("This is another method")
	
	MyClass.class_method()         # 调用类方法
	```

在上面的例子中，`class_method` 是一个类方法，其中的 `cls` 参数表示类本身。在 `class_method` 中，我们可以通过 `cls` 访问类属性 `class_attr`，并调用类的其他方法 `other_method`。

需要注意的是，`cls` 只是一个约定俗成的参数名，并不是 Python 语法的一部分。你也可以使用其他名称，例如 `klass` 或 `self`（虽然这个名称更容易引起混淆，因为在实例方法中通常使用 `self`）。使用 `cls` 只是为了更好地表达代码的意图和约定。
```

```ad-info
在Python中，类方法（class method）和实例方法（instance method）是不同类型的方法，它们在定义和使用上有一些区别。

1.  定义：
    
	-   **类方法使用 `@classmethod` 装饰器来标识，通常第一个参数为 `cls`，表示类本身**。可以通过 `classmethod` 装饰器来定义类方法。
    -   实例方法没有特殊的装饰器，通常第一个参数为 `self`，表示实例本身。在类中定义普通的函数即可成为实例方法。
2.  调用：
    
	-   **类方法可以通过类本身直接调用，也可以通过实例调用**。例如，`ClassName.class_method()` 或者 `instance.class_method()`。
    -   **实例方法只能通过实例调用**。例如，`instance.instance_method()`。
3.  参数：
    
    -   类方法的第一个参数通常被命名为 `cls`，表示类本身。可以通过 `cls` 访问类的属性和调用类的方法。
    -   实例方法的第一个参数通常被命名为 `self`，表示实例本身。可以通过 `self` 访问实例的属性和调用实例的方法。
4.  访问属性：
    
    -   类方法不能直接访问实例的属性，因为类方法是与类本身相关联的，没有直接访问实例的能力。
    -   实例方法可以直接访问实例的属性，因为实例方法是在实例上调用的，可以通过 `self` 参数访问实例的属性。

综上所述，类方法主要与类本身相关，通常用于定义和操作类级别的数据和行为。实例方法与实例相关，通常用于操作实例级别的数据和行为。根据具体的需求，选择适合的方法类型来定义类中的方法。
```

##### example 1 实例方法
```python
class MyClass:
    def __init__(self, x):
        self.x = x
    
    def instance_method(self):
        print("This is an instance method.")
        print("The value of x is:", self.x)
    
my_object = MyClass(10)
my_object.instance_method()
```
```text
This is an instance method.
The value of x is: 10
```

##### example 2 类方法
```python
class MyClass:
    class_variable = 20
    
    @classmethod
    def class_method(cls):
        print("This is a class method.")
        print("The value of class_variable is:", cls.class_variable)
    
MyClass.class_method()
```
```text
This is a class method.
The value of class_variable is: 20
```

