

## 类型注解

##### 变量注解：
`name: str = "Tom" 
 age: int = 18 
 score: float = 95.5 
 is_active: bool = True`

##### 函数参数注解：
`def greet(name: str) -> str: 
	return f"Hello, {name}"`
这里：
`name: str`
表示参数 name 期望是字符串。
`-> str`
表示函数返回值期望是字符串。
多个参数：
`def add(a: int, b: int) -> int: 
	return a + b`
没有返回值时：
`def print_user(name: str) -> None: 
	print(name)

有类型注解的参数
`def add(a: int, b: int,seed:int = 7) 
	return a + b
定义一个名为 seed 的参数，它推荐是 int 类型，如果调用时没传，就使用默认值 7。
	


##### 容器类型注解

列表：
`numbers: list[int] = [1, 2, 3]`
字典：
`user: dict[str, int] = {"age": 18}`
元组：
`point: tuple[int, int] = (3, 4)`
集合：
`ids: set[int] = {1, 2, 3}`
嵌套类型：
`users: list[dict[str, str]] = [ {"name": "Tom"}, {"name": "Alice"} ]`



## 元组

元组，英文是 tuple，是 Python 中一种**有序、不可变**的数据容器。
**1. 元组的基本定义**
元组用小括号表示：
`t = (1, 2, 3)`
也可以省略小括号：
`t = 1, 2, 3`
空元组：
`t = ()`
只有一个元素的元组，必须加逗号：
`t = (1,)`
注意：
`t = (1)`
这不是元组，而是整数 1。

**2. 元组的特点**

元组有三个重要特点：

- 有序：元素有固定顺序
- 可重复：可以有重复元素
- 不可变：创建后不能修改元素本身

`t = (1, 2, 2, 3)`

可以通过索引访问：

`print(t[0]) # 1 print(t[1]) # 2`

但不能修改：

`t[0] = 100 # 报错`

**3. 元组可以存放不同类型的数据**

`person = ("Tom", 18, True)`

一个元组里可以同时放字符串、整数、布尔值、列表、字典等。

`data = ("Tom", [1, 2, 3], {"age": 18})`

**4. 元组的访问**

索引从 0 开始：

`t = ("a", "b", "c") print(t[0]) # a print(t[1]) # b print(t[-1]) # c`

负数索引表示从后往前：

`t[-1] # 最后一个元素 t[-2] # 倒数第二个元素`

**5. 元组切片**

`t = (0, 1, 2, 3, 4, 5) 
print(t[1:4]) # (1, 2, 3)
print(t[:3]) # (0, 1, 2) 
print(t[3:]) # (3, 4, 5) 
print(t[::2]) # (0, 2, 4) 
print(t[::-1]) # (5, 4, 3, 2, 1, 0)`

切片不会改变原元组，而是产生一个新元组。

**6. 元组不可变，但里面的可变对象可以变**

这是一个重要点。

`t = (1, 2, [3, 4]) 
t[2].append(5) 
print(t) # (1, 2, [3, 4, 5])`

为什么可以？

因为元组本身保存的是对象引用。不能把 t[2] 换成别的对象，但如果 t[2] 指向的是一个列表，那么列表本身可以修改。
不允许：
`t[2] = [9, 9] # 报错`
允许：
`t[2].append(5)`

**7. 元组的遍历**

`t = ("Tom", "Alice", "Jack") 
for name in t: 
	print(name)`

带索引遍历：

`for index, value in enumerate(t): 
	print(index, value)`

**8. 元组解包**

元组可以解包，把元素分别赋值给变量。
`point = (3, 4)
x, y = point 

print(x) # 3 
print(y) # 4`

多个变量交换值：

`a = 1 
b = 2 
a, b = b, a`

函数返回多个值时，本质上也是元组：

`def get_user(): 
	return "Tom", 18 
name, age = get_user()`

使用 * 接收多个值：

`t = (1, 2, 3, 4, 5) 

a, *middle, b = t 
print(a) # 1
print(middle) # [2, 3, 4] 
print(b) # 5`

注意，带 * 的变量接收到的是列表。

**9. 元组常用方法**

元组的方法很少，因为它不可变。

count()：统计某个元素出现次数

`t = (1, 2, 2, 3) 
print(t.count(2)) # 2`

index()：查找元素第一次出现的位置

`t = ("a", "b", "c") 
print(t.index("b")) # 1`

如果找不到，会报错：

`t.index("x") # ValueError`

**10. 常用操作**

长度：

`len(t)`

判断元素是否存在：

`2 in t`

拼接：

`(1, 2) + (3, 4)`

重复：

`(1, 2) * 3`

最大值、最小值、求和：

`nums = (1, 2, 3)
max(nums) 
min(nums) 
sum(nums)`

排序：

`t = (3, 1, 2) 
result = sorted(t) 
print(result) # [1, 2, 3]`

注意：sorted() 返回的是列表，不是元组。

如果想要元组：

`result = tuple(sorted(t))`

**11. 元组和列表的区别**

|对比|元组 tuple|列表 list|
|---|---|---|
|写法|(1, 2, 3)|[1, 2, 3]|
|是否可变|不可变|可变|
|是否有序|有序|有序|
|能否重复|能|能|
|常用场景|固定数据|经常修改的数据|

例如：

`point = (3, 4) # 坐标固定 scores = [80, 90] # 成绩可能修改`

**12. 元组和字符串**

字符串也有点像元组，因为它也是有序、不可变序列。

`s = "hello" 
print(s[0]) # h`

不能修改某个字符：

`s[0] = "H" # 报错`

但可以生成新字符串：

`s = "H" + s[1:]`

**13. 元组和字典键**

因为元组不可变，所以元组可以作为字典的键。

`locations = { (116.4, 39.9): "Beijing", (121.5, 31.2): "Shanghai" }`

但是，如果元组里面包含列表这种可变对象，就不能作为字典键：

`key = (1, [2, 3]) d = {key: "value"} # 报错`

原因是列表不可哈希。

**14. namedtuple**

普通元组通过索引访问，有时可读性不好：

`person = ("Tom", 18) 
print(person[0])`

可以使用 namedtuple：

`from collections import namedtuple 
Person = namedtuple("Person", ["name", "age"]) 
p = Person("Tom", 18) 
print(p.name)
print(p.age)`

它本质上仍然像元组，但可以通过名字访问字段。

现在很多场景也可以用 dataclass：

`from dataclasses import dataclass 
@dataclass(frozen=True)
class Person: 
	name: str 
	age: int`

**15. tuple() 函数**

可以用 tuple() 把其他可迭代对象转换成元组。

`tuple([1, 2, 3]) 
tuple("abc") 
tuple(range(3))`

结果：

`(1, 2, 3) 
('a', 'b', 'c') 
(0, 1, 2)`

**16. 元组的使用场景**

元组常用于：

- 表示固定结构的数据
- 函数返回多个值
- 坐标、日期、RGB 颜色等
- 字典键
- 防止数据被随意修改
- 多变量赋值和交换
- 解包操作

示例：

`point = (10, 20) rgb = (255, 0, 0) date = (2026, 6, 10)`

函数返回多个值：

`def divide(a, b): 
	return a // b, a % b 
quotient, remainder = divide(10, 3)`

**17. 元组的常见坑**

单元素元组必须加逗号：

`t = (1,)`

不是：

`t = (1)`

元组不可变不等于里面所有对象都不可变：

`t = ([1, 2],) 
 t[0].append(3)`

sorted() 返回列表：

`sorted((3, 1, 2)) # [1, 2, 3]`

解包数量要匹配：

`a, b = (1, 2, 3) # 报错`

除非使用 *：

`a, *b = (1, 2, 3)`

**18. 简短总结**

元组 tuple 是 Python 中一种**有序、不可变、可重复**的数据结构。

它适合保存固定不变的一组数据：

`point = (3, 4) color = (255, 0, 0) user = ("Tom", 18)`

核心记住三点：

`t = (1, 2, 3)`

- 可以访问：t[0]
- 不能修改：t[0] = 100 会报错
- 单元素元组要写：(1,)




# 字典

本节函数：  
get()		
dict()
pop()
clear()
update()
**`dict.fromkeys()`**。//这里必须是dict调用,`fromkeys()` 是特殊的“类方法”
setdefault(key[, default])
## 1. 字典的核心特征

- **键值对（Key-Value）结构**：数据以 `键: 值` 的形式成对存储。
    
- **键的唯一性**：同一个字典中，键（Key）必须是**独一无二**的。如果强行赋相同键的值，后面的会覆盖前面的。
    
- **键的不可变性**：键必须是不可变数据类型（如字符串、数字、元组），不能是列表或字典。值（Value）则可以是任何类型。
    
- **有序性**：在 Python 3.7 及以上版本中，字典会记住元素插入的顺序（在此之前的版本是无序的）。
- 字典的“值”可以是**任何** Python 数据类型。同一个字典里，你完全可以把字符串、数字、列表、甚至另一个字典混在一起作为值。
```
mixed_keys = {
    "title": "Python Basics",  # 键是字符串
    1: "First Chapter",        # 键是整数
    3.14: "Pi Value",          # 键是浮点数
    (10, 20): "Coordinates"    # 键是元组 (Tuple)
}
```
要打印字典里的单个数据，你需要通过它对应的“键（Key）”来提取。在 Python 中，主要有两种非常常用的提取和打印方法：
##### 方法一：使用方括号 `[]`（最直接）

这是最直观的写法，直接把键的名字放在方括号里丢给 `print()` 函数。
```
student = {"name": "张三", "age": 18, "math_score": 95}

# 打印特定键的值
print(student["name"])        # 输出: 张三
print(student["math_score"])  # 输出: 95
```
##### 方法二：使用 `.get()` 方法（最安全，强烈推荐）
```
student = {"name": "张三", "age": 18, "math_score": 95}

# 正常打印存在的键
print(student.get("name"))  # 输出: 张三

# 尝试打印一个不存在的键 "hobby"
print(student.get("hobby")) # 输出: None (程序安全运行，不会报错)

#字典的 get() 方法可以在键不存在时返回默认值
student.get(键, 默认值)

student.get("gender",male)
如果字典里有 "gender"，就返回它的值；如果没有，就返回 male。
```
为了避免因为键不存在而导致程序报错，在实际开发中，我们通常更倾向于使用 `.get()` 方法。
## 2. 创建字典
```
# 1. 使用花括号（最常用）
person = {"name": "Alice", "age": 25, "city": "New York"}

# 2. 创建空字典
empty_dict = {}
empty_dict_2 = dict()

# 3. 使用 dict() 函数
car = dict(brand="Ford", model="Mustang", year=1964)
```

## 3. 基本操作：增、删、改、查

#### 查（获取元素）

- **直接访问**：`person["name"]` （注意：如果键不存在，会报错 `KeyError`）。
    
- **安全访问（强烈推荐）**：使用 `.get()` 方法。如果键不存在，不会报错，而是返回 `None`（或者你指定的默认值）。
```
print(person.get("name"))       # 输出: Alice
print(person.get("salary", 0))  # 输出: 0 (因为键不存在，返回默认值 0)
```
#### 增与改

直接为键赋值即可。如果键存在，就是**修改**；如果键不存在，就是**新增**。
```
person["age"] = 26        # 修改：将 age 改为 26
person["job"] = "Engineer" # 新增：添加键值对 "job": "Engineer"
```
#### 删（移除元素）

- `pop(key)`：删除指定键，并返回它的值。
    
- `del dict[key]`：使用 `del` 关键字直接删除。
    
- `clear()`：清空字典里的所有内容。
```
job = person.pop("job")  # 删除 "job" 并将值赋给变量
del person["city"]       # 直接删除 "city"
person.clear()           # 字典变成 {}
```
## 4. 遍历字典

字典提供了三种极具实用性的内置方法来提取视图对象：`.keys()`（所有键）、`.values()`（所有值）和 `.items()`（所有键值对）。
```
student = {"math": 90, "english": 85, "history": 88}

# 1. 遍历所有的键（默认方式）
for subject in student.keys():  # 或者直接写 for subject in student:
    print(subject)

# 2. 遍历所有的值
for score in student.values():
    print(score)

# 3. 同时遍历键和值（最常用）
for subject, score in student.items():
    print(f"{subject} 的分数是: {score}")
```
## 5. 进阶与高效技巧

#### 字典推导式 (Dictionary Comprehension)

和列表推导式类似，你可以用一行代码快速生成字典。
```
# 生成一个键为 1-5，值为其平方的字典
squares = {x: x**2 for x in range(1, 6)}
# 输出: {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```
```
# 输出: {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```
#### 字典合并 (Python 3.9+ 新特性)

你可以使用 `|` 运算符非常优雅地合并两个字典。如果有重复的键，后面的字典会覆盖前面的。
```
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}

merged = dict1 | dict2
# 输出: {'a': 1, 'b': 3, 'c': 4}
```
#### 更新字典批量数据

使用 `.update()` 方法可以将另一个字典（或包含键值对的可迭代对象）批量更新到当前字典中。当前字典没有的，就相当于增加，有的就被覆盖
```
person.update({"age": 30, "hobby": "reading"})
```
## 6.**`dict.fromkeys(iterable[,values])`**。
`fromkeys` 是 Python 字典的一个**类方法**，用于快速创建一个新字典，其中键来自给定的可迭代对象，所有键可以共享同一个值（默认为 `None`）。
```
dict.fromkeys(iterable[, values])
```
##### 1. 参数拆解

- **`iterable`（必填）**：一个可迭代对象（比如列表、元组、字符串）。它里面的每一个元素，都会成为新字典里的“键（Key）”。
    
- **`values`（可选）**：你想给这些键统一赋予的“初始值（Value）”。如果你不填这个参数，Python 会默认把所有的值都设为 `None`。

**场景一：不传 `values`（默认值为 None）** 假设你想建立一个学生名单，但成绩还没出，你可以用他们的名字作为键，批量创建一个字典：
```
names = ["张三", "李四", "王五"]
scores = dict.fromkeys(names)

print(scores)
# 输出: {'张三': None, '李四': None, '王五': None}
```
**场景二：传入 `values`（统一设定一个值）** 假设你想给新注册的用户统一发 100 个积分：
```
users = ("Alice", "Bob", "Charlie")
points = dict.fromkeys(users, 100)

print(points)
# 输出: {'Alice': 100, 'Bob': 100, 'Charlie': 100}
```
### 进阶避坑指南（极其重要）

这是 Python 新手最容易犯的错误之一，也是面试常考题！

**坑在哪里？** 如果你传给 `values` 的是一个**可变数据类型**（比如咱们之前聊过的列表 `list` 或字典 `dict`），那么新生成的字典里，**所有的键都会共享这同一个列表的内存地址！**

**错误演示：** 你想给每个学生建立一个空的选课列表：
```
students = ["小明", "小红"]
# 尝试给每个学生分配一个空列表 []
courses = dict.fromkeys(students, []) 

# 小明选了一门"数学"
courses["小明"].append("数学")

print(courses)
# 💥 灾难发生！输出: {'小明': ['数学'], '小红': ['数学']}
# 因为他们用的是同一个列表，小明选课，小红的列表也跟着变了！
```
**如何正确避坑？** 遇到需要给每个键赋一个独立的空列表（或字典）时，**不要用 `fromkeys()`**。老老实实使用咱们之前提到的“字典推导式”：
```
courses = {student: [] for student in students}
# 这样每个人分到的就是相互独立的抽屉了
```
### 7. setdefault(key[, default])
##### 1. 参数拆解
- **`key`（必填）**：你要在字典里查找的键。
- **`default`（可选）**：如果字典里**没有**这个键，你希望存入的默认值。如果不填，默认就是 `None`
##### 2. 代码演示：它是怎么工作的？

它的运行逻辑分两种情况：

**情况一：键已经存在（它就相当于普通的查询）**
```
student = {"name": "张三", "age": 18}

# 字典里已经有 "age" 了，setdefault 不会做任何修改，直接返回原来的值
age = student.setdefault("age", 20)

print(age)      # 输出: 18 (并没有变成20)
print(student)  # 输出: {'name': '张三', 'age': 18} (字典没变)
```
情况二：键不存在（它会充当“新增”的角色）
```
student = {"name": "张三"}

# 字典里没有 "math_score"，setdefault 会把 "math_score": 60 存进字典，并返回 60
score = student.setdefault("math_score", 60)

print(score)    # 输出: 60
print(student)  # 输出: {'name': '张三', 'math_score': 60} (字典被修改了！)
```
##### 灵魂拷问：它和 `.get()` 有什么区别？
新手极容易把 `setdefault()` 和我们之前学的 `.get()` 搞混，因为它们俩长得太像了。核心区别在于“是否会修改原字典”：
- **`.get(key, default)` 是“只读的”**：如果找不到键，它只是**口头**上给你一个默认值，但不会把这个键值对写进字典里。字典还是原来的样子。
- **`.setdefault(key, default)` 是“读写的”**：如果找不到键，它不仅给你默认值，还会**强行把这个键和默认值写进字典里**。
##### 真正的高级用法：为什么要发明这个方法？

`setdefault` 最强大的应用场景，是用来处理“字典里的值是列表（或字典）”的情况，比如给数据分类。
假设我们要把一堆水果按首字母分类，放进不同的列表里：
如果使用 `setdefault`，一行代码搞定：
```
fruits = ["apple", "banana", "avocado", "blueberry"]
grouped_fruits = {}

for fruit in fruits:
    first_letter = fruit[0]  
    # 如果没这个字母，就建一个空列表 [] 并返回；如果有，就直接返回已有的列表。接着直接 append！
    grouped_fruits.setdefault(first_letter, []).append(fruit)

print(grouped_fruits)
# 输出: {'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry']}
```

```
fruits = ["apple", "banana", "avocado", "blueberry"]
grouped_fruits = {}
for fruit in fruits:
    first_letter = fruit[4] 
    print(first_letter)
#结果：
e
n
a
b
就是fruit[4]的话就是打印每个单词的第5个位置的字母
```
### 8.字典的嵌套
##### 姿势一：字典里套字典 (Dict in Dict)

这是最经典的嵌套。当你需要描述一个个体的多维度详细信息时，就会用到它。

**场景：** 记录一个班级里不同学生的详细档案。

Python

```
students_info = {
    "张三": {"age": 18, "city": "北京", "math_score": 95},
    "李四": {"age": 19, "city": "上海", "math_score": 88}
}
```

**🔑 如何提取数据？（像开门一样，一把钥匙开一扇门）** 要拿到张三的数学成绩，你需要按顺序提供两把钥匙：先找“张三”，再找“math_score”。
Python

```
print(students_info["张三"]["math_score"])  # 输出: 95
```

##### 姿势二：字典里套列表 (List in Dict)

这就是咱们在前面聊 `setdefault` 给水果分类时用到的结构！当一个事物包含多个并列的子项目时，非常适合这种写法。

**场景：** 记录一家餐厅不同分类下的菜单。

Python

```
menu = {
    "主食": ["炒饭", "拉面", "水饺"],
    "饮料": ["可乐", "橙汁"],
    "甜点": ["冰淇淋"]
}
```

**🔑 如何提取数据？（先开字典的门，再用列表的索引）** 如果要拿到“拉面”，先用键找到“主食”这个列表，再用数字索引 `[1]` 找到第二个元素。

Python

```
print(menu["主食"][1])  # 输出: 拉面
```

##### 姿势三：列表里套字典 (Dict in List)

这在实际开发（尤其是网站爬虫和处理后台数据库数据）中简直**太常见了**。当你有大批量的、结构相同的数据时，通常会把它们整理成一个个小字典，然后统一排队塞进一个大列表里。

**场景：** 淘宝购物车里的商品列表。

Python

```
cart = [
    {"name": "机械键盘", "price": 499, "qty": 1},
    {"name": "无线鼠标", "price": 129, "qty": 2},
    {"name": "鼠标垫", "price": 29, "qty": 1}
]
```

**🔑 如何提取数据？（先排队找位置，再开门找属性）** 如果要拿到“无线鼠标”的价格，先找到它在列表里的位置（第 2 个，索引为 1），再提取 "price"。

Python

```
print(cart[1]["price"])  # 输出: 129
```

### 💡 进阶修改与操作

嵌套虽然看起来层级很多，但只要你**顺藤摸瓜**找准了位置，修改它的方式和普通字典/列表没有任何区别：

Python

```
# 1. 修改张三的城市为 "广州" (Dict in Dict)
students_info["张三"]["city"] = "广州"

# 2. 给菜单的饮料区追加一个 "雪碧" (List in Dict)
menu["饮料"].append("雪碧")

# 3. 把购物车里鼠标的数量改为 3 (Dict in List)
cart[1]["qty"] = 3
```

无论是多么复杂的结构，底层逻辑都是：**一层一层地剥开它，只要定位准确了，想怎么操作都可以。**

