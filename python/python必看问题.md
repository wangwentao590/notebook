1、job = person.pop("job") # 删除 "job" 并将值赋给变量
del person["city"] # 直接删除 "city"为什么一个用.(),一个是[]，还有什么规律吗
答：这是**“对象方法（Method）”和**“内置语句/操作符（Statement / Operator）”**的区别
##### 第一种：`.()` —— 对象的方法 (Method)

**规律解释：** 当你在一个变量名后面加一个点 `.`，再加上单词和圆括号 `()` 时，你是在**调用这个对象自带的专属技能（方法）**。

- **角色设定**：在这个场景里，字典 `person` 是一个活生生的“对象”。作为字典，它天生自带一些技能，比如 `pop`（弹出）、`clear`（清空）、`get`（获取）。
- **行为模式**：你通过 `.` 告诉字典：“嘿，执行你的 `pop` 技能，目标是 `'job'`。”
- **核心特征（为什么能赋值）**：因为这是一个函数调用，字典在执行完 `pop` 技能后，会把那个被删除的值作为“战利品”返回给你。所以你才能用 `job = ...` 把这个值接住。
##### 第二种：`del` 和 `[]` —— 全局指令与地址访问

**规律解释：** 这里其实是由两部分组成的：`del`（全局指令）和 `person["city"]`（地址定位）。

1. **`[]` 是什么？（定位器）** 在 Python 中，方括号 `[]` 的统一规律是“精准定位”。无论是列表找索引（`list[0]`），还是字典找键（`dict["city"]`），方括号的意思都是：“我要拿到存在这个特定位置里的东西”。

2. **`del` 是什么？（毁灭指令）**`del` (delete) 不是字典专属的技能，而是 Python 这门语言的**最高级内置指令**（就像 `if`、`for` 一样）。它的作用非常暴力：将后面跟着的那个内存地址里的东西彻底抹杀。
- **行为模式**：你先用 `person["city"]` 指着内存里的一个格子，然后对 Python 解释器下达指令 `del`：“用推土机把这个格子推平。”
- **核心特征（为什么不能赋值）**：`del` 只是一个毁灭动作，它不负责交出任何东西。如果你写 `x = del person["city"]`，Python 会直接报错，因为 `del` 不会有任何“返回值”。
##### 总结：日常写代码的通用规律

以后你在 Python 里看到不同的括号和写法，可以用这套规律来判断

2、python中对象其实是类名（参数）对吗，写成变量名=类名（参数），这样的其实是用变量名代指了这个对象，是吗
在python中，变量名 = 类名(参数)
这句话的意思是：

> 调用类，创建一个对象，然后让变量名引用这个对象。
例如：

```
class Dog:
    def __init__(self, name):
        self.name = name

d = Dog("旺财")
```
这里发生了几件事：

1. Dog("旺财") 创建了一个 Dog 类的对象
2. Python 自动调用 __init__(self, name) 初始化对象
3. 变量 d 保存了这个对象的引用
4. 以后可以用 d 来操作这个对象
`print(d.name) # 旺财`
d = Dog("旺财")
不是“d 就是对象本身”，而是：d 是一个变量名，它引用了 Dog("旺财") 创建出来的对象。

return 类名(参数) 意思就是：**创建一个对象，并把这个对象返回出去**。
```
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age


def create_student():
    return Student("张三", 18)


s = create_student()
print(s.name)  # 张三
print(s.age)   # 18
```
return Student("张三", 18)
等价于：
```
student = Student("张三", 18)
return student
```
Student("张三", 18) 会自动创建对象，并自动调用 ____init___ _来初始化；return Student("张三", 18) 就是把这个初始化好的对象直接返回。

3、try........finally和try.........except有什么区别
try...except 和 try...finally 都是 Python 的异常处理结构，但作用不一样。
**1. try...except：处理异常**
try...except 用来**捕获并处理错误**。
```
try: 
	x = 10 / 0 
 except ZeroDivisionError: 
	print("不能除以 0")
```
执行逻辑：

1. 先执行 try 里的代码
2. 如果没有异常，跳过 except
3. 如果发生指定异常，执行对应的 except

**2. try...finally：无论是否异常都执行**

finally 用来放**一定要执行的代码**。

`try: 
	x = 10 / 0
 finally: 
	 print("无论是否报错，我都会执行")`

这段代码会先打印：

`无论是否报错，我都会执行`

然后程序仍然报 ZeroDivisionError，因为 finally 不负责处理异常。

它常用于释放资源：

`f = open("test.txt", "r", encoding="utf-8") try: content = f.read() finally: f.close()`

意思是：不管读文件成功还是失败，都关闭文件。

**try...except...finally 一起使用**

```
try: 
	x = 10 / 0 
except ZeroDivisionError: 
	print("捕获到除零错误") 
finally: 
	print("最后一定执行")
```

输出：
`捕获到除零错误 最后一定执行`

**3. 核心区别**

|结构|作用|是否处理异常|
|---|---|---|
|try...except|捕获并处理异常|是|
|try...finally|保证代码一定执行|否|
|try...except...finally|既处理异常，又保证清理|是|
