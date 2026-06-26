1、type(x)：告诉你括号里的那个东西（变量或数据），到底属于什么数据类型。
```
# 1. 基本数据类型
print(type(100))        # 输出: <class 'int'>      (整数)
print(type(3.14))       # 输出: <class 'float'>    (浮点数)
print(type("Hello"))    # 输出: <class 'str'>      (字符串)
print(type(True))       # 输出: <class 'bool'>     (布尔值)

# 2. 我们之前聊过的数据结构
print(type([1, 2, 3]))  # 输出: <class 'list'>     (列表)
print(type((1, 2, 3)))  # 输出: <class 'tuple'>    (元组)
print(type({"a": 1}))   # 输出: <class 'dict'>     (字典)

# 3. 甚至可以查函数自身的类型
print(type(print))      # 输出: <class 'builtin_function_or_method'>
```
2、获取文件路径
```
ROOT_DIR = Path(_file).resolve().parent[n]
#_file_是python的内置变量，表示当前文件路径（相对路径或绝对路径）
Path（_file_）是从pathlib模块导入Path类，需要写上from pathlib import Path
resolve()解析相对路径，返回绝对路径
.parent是获取路径的父目录
resolve()和resolve().parent的区别在于前者返回文件本身的绝对路径，后者返回文件所在目录的绝对路径，就是说后者输出的路径不会包含当前文件名
二者使用场景的区别在于是需要引文当前文件本身还是当前文件所在目录的其他文件/目录
```

3、lower()
lower() 是 Python 字符串的方法，用来把字符串中的**大写字母转换成小写字母**。
```
s = "Hello Python"
print(s.lower())
输出：

hello python
注意：lower() 不会修改原字符串，而是返回一个新的字符串。

补充几个类似方法：

"hello".upper() # HELLO 
"hello".capitalize() # Hello 
"Hello".swapcase() # hELLO`
```
4、f-string
f-string 是 Python 里**把变量塞进字符串**的一种写法。
前面加一个 f：
```
name = "Alice"
age = 18

text = f"{name} is {age} years old"
```
结果是：`"Alice is 18 years old"`
它会把 {} 里面的 Python 表达式算出来，然后放进字符串里。
常见用途：
`loss = 0.123456 print(f"loss = {loss:.2f}")`
结果：
`loss = 0.12`
这里 :.2f 表示保留两位小数。

5、getattr(self, k)
getattr(self, k) 是 Python 的内置函数，用来**按名字取对象的属性**。根据一个字符串变量 `k` 的内容，去获取当前对象 `self` 中对应的属性值。
例子：
假设你有一个类：
```
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(10, 20)
```
如果你想获取属性 `x`，除了使用 `p.x`，还可以这样做：
```
attr_name = "x"
value = getattr(p, attr_name)  # 等同于 p.x
print(value)  # 输出 10
```
