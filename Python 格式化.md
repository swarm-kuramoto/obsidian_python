
[Python format 格式化函数](https://www.runoob.com/python/att-string-format.html)

在 Python 中，有几种常用的字符串格式化方法，可以根据不同的需求选择适合的方法。以下是几种常见的字符串格式化方法：
1.  使用百分号（%）进行格式化：

    -   `%s`：字符串格式化，用于替换字符串占位符。
    -   `%d`：整数格式化，用于替换整数占位符。
    -   `%f`：浮点数格式化，用于替换浮点数占位符。
    -   `%x`：十六进制格式化，用于替换十六进制数占位符。 

示例：

```python
name = "Alice"
age = 25
print("My name is %s and I'm %d years old." % (name, age))
```

    
2.  使用字符串的 `format()` 方法：
    
    -   使用花括号 `{}` 标记占位符，通过 `format()` 方法传入相应的值。
    -   可以使用位置参数或关键字参数指定要替换的值。 

示例：

```python 
name = "Alice"
age = 25
print("My name is {} and I'm {} years old.".format(name, age))
```

3.  使用 f-字符串（f-string）：
    
    -   在字符串前面加上 `f` 前缀，可以在字符串中直接使用表达式，并在花括号 `{}` 中使用变量或表达式进行替换。
    -   f-字符串支持直接引用变量、调用函数和进行简单的表达式计算。 

示例：

```python
name = "Alice"
age = 25
print(f"My name is {name} and I'm {age} years old.")
```

```ad-info
`!s` vs `!r`

	```text
	val = 'test'
	
	str1 = f'str1 is {val}'
	str2 = f'str2 is {val!s}'
	str3 = f'str3 is {val!r}'
	
	print(str1)
	print(str2)
	print(str3)
	
	# output
	# str1 is test
	# str2 is test
	# str3 is 'test'
	```

`!s`相当于`str(val)` `!r`相当于`repr(val)`

	```text
	print(str('test'))
	print(repr('test'))
	
	#output
	# test
	# 'test'
	```
```
       
4.  使用模板字符串（Template Strings）：
    
    -   使用 `string.Template` 类来创建模板对象，通过替换占位符 `${}` 中的变量来生成最终的字符串。
    -   模板字符串提供了一种相对较简单的方式来进行字符串替换。
	
示例：

```python
from string import Template

name = "Alice"
age = 25

template = Template("My name is ${name} and I'm ${age} years old.")
result = template.substitute(name=name, age=age)
print(result)
```

```ad-info
在 Python 中，`Template` 是 `string` 模块中的一个类，用于创建模板字符串并进行简单的字符串替换。`Template` 类提供了一种简单的方式来进行字符串替换，适用于一些基本的文本生成和字符串格式化需求。

下面是使用 `Template` 的基本示例：

	```python
	from string import Template
	
	# 创建模板对象
	template = Template("Hello, $name!")
	
	# 替换变量并生成最终字符串
	result = template.substitute(name="Alice")
	print(result)
	```

输出：

	```
	Hello, Alice!
	```

在模板字符串中，通过 `$` 符号和变量名来指定要替换的部分。调用 `substitute()` 方法并传入相应的参数来生成最终的字符串。

`Template` 类还提供了一些其他方法，如 `safe_substitute()`，它与 `substitute()` 类似，但在找不到对应变量时不会引发异常，而是保留原始占位符。这对于处理缺少某些变量的情况可能更加安全。

此外，`Template` 类还支持一些高级功能，如更复杂的占位符形式和使用不同的占位符定界符。详细的用法和更多示例可以参考 Python 官方文档中关于 `string.Template` 的说明。

需要注意的是，对于更复杂的字符串格式化需求，建议使用其他字符串格式化方法，如 f-字符串（f-string）或 `format()` 方法，因为它们提供了更强大和灵活的功能。**`Template` 类主要适用于一些简单的字符串替换场景。**
```
  
    

以上是几种常见的字符串格式化方法。根据个人偏好和具体需求，选择适合的方法来格式化字符串。



