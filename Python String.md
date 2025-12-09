Python中常见的字符串方法：

1.  `str.capitalize()`: 将字符串的**第一个字符**转换为大写，其他字符转换为小写。
    
2.  `str.lower()`: 将字符串中的所有字符转换为小写。
    
3.  `str.upper()`: 将字符串中的所有字符转换为大写。
    
4.  `str.title()`: 将字符串中的**每个单词的首字母**转换为大写。
    
5.  `str.swapcase()`: 将字符串中的大小写字母互换。
    
6.  `str.strip()`: 移除字符串开头和结尾的空白字符（包括空格、制表符、换行符等）。
    
7.  `str.lstrip()`: 移除字符串开头的空白字符。
    
8.  `str.rstrip()`: 移除字符串结尾的空白字符。
    
9.  `str.startswith(prefix)`: 检查字符串是否以指定的前缀开头。
    
10.  `str.endswith(suffix)`: 检查字符串是否以指定的后缀结尾。
    
11.  `str.find(substring)`: 查找子字符串在字符串中第一次出现的位置，**返回索引值**，如果找不到返回-1。
    
12.  `str.rfind(substring)`: 查找子字符串在字符串中最后一次出现的位置，**返回索引值**，如果找不到返回-1。
    
13.  `str.index(substring)`: 类似于`find()`方法，但是如果子字符串不存在会引发`ValueError`异常。
    
14.  `str.rindex(substring)`: 类似于`rfind()`方法，但是如果子字符串不存在会引发`ValueError`异常。
    
15.  `str.count(substring)`: 统计子字符串在字符串中出现的次数。
    
16.  `str.replace(old, new)`: 将字符串中的所有旧子字符串替换为新的子字符串。
    
17.  `str.join(iterable)`: 将可迭代对象中的字符串连接起来，用当前字符串作为分隔符。
    
18.  `str.split(sep=None, maxsplit=-1)`: 将字符串分割成子字符串列表，默认以空白字符作为分隔符。
    
19.  `str.splitlines(keepends=False)`: 将字符串按行分割成列表。
    
20.  `str.center(width, fillchar=' ')`: 将字符串居中，并用`fillchar`指定的字符在两侧填充。
    
21.  `str.ljust(width, fillchar=' ')`: 将字符串左对齐，并用`fillchar`指定的字符在右侧填充。
    
22.  `str.rjust(width, fillchar=' ')`: 将字符串右对齐，并用`fillchar`指定的字符在左侧填充。
    
23.  `str.zfill(width)`: 在字符串左侧填充零，使字符串的长度达到指定的宽度。
    
24.  `str.isalnum()`: 检查字符串是否由字母和数字组成。
    
25.  `str.isalpha()`: 检查字符串是否只包含字母。
    
26.  `str.isdigit()`: 检查字符串是否只包含数字。
    
27.  `str.isnumeric()`: 检查字符串是否只包含数字字符。
    
28.  `str.islower()`: 检查字符串中的字母是否全部小写。
    
29.  `str.isupper()`: 检查字符串中的字母是否全部大写。
    
30.  `str.isspace()`: 检查字符串是否只包含空白字符。

```ad-info
	`str.join( )` 用法示例
	# 使用 str.join() 连接字符串列表
	words = ["Hello", "World", "Python", "Programming"]
	separator = " "
	result = separator.join(words)
	print(result)  # 输出: Hello World Python Programming
	
	# 使用 str.join() 连接元组中的字符
	letters = ("a", "b", "c", "d", "e")
	separator = "-"
	result = separator.join(letters)
	print(result)  # 输出: a-b-c-d-e
	
	# 使用 str.join() 连接数字列表，并转换为字符串
	numbers = [1, 2, 3, 4, 5]
	separator = ", "
	result = separator.join(str(num) for num in numbers)
	print(result)  # 输出: 1, 2, 3, 4, 5
```

---------------------------------------------------------------------------------------

String literals are written in a variety of ways:
-   Single quotes: `'allows embedded "double" quotes'`
    
-   Double quotes: `"allows embedded 'single' quotes"`
    
-   Triple quoted: `'''Three single quotes'''`, `"""Three double quotes"""`

Triple quoted strings may span multiple lines - all associated whitespace will be included in the string literal.