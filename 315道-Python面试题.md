#### 0. 为什么学习Python？

#### 数据科学
这是许多程序员在2018年学习Python的一个最大的原因。是什么让Python成为数据科学和机器学习的首选语言？不久之前R语言不是最好的吗？我认为Python提供关于AI、DataScience、机器学习PyBrain，NumPy和PyMySQL的库和框架就是其中一个原因。

#### 机器学习
这也是为什么程序员在2018年学习Python的另一个原因。

#### 网站开发
优质的开发是学习Python的另一个原因。它提供了许多好的库和框​​架，例如Django和Flask使Web开发变得非常简单。PHP中需要花费数小时的任务可以在几分钟内完成。Python也被用于网络爬虫。像Reddit这样互联网上的一些流行网站是使用Python构建的。

#### 库和框架
Python有满足不同需求的库。Django和Flask是Web开发中最受欢迎的两个，而NumPy和SciPy是用于数据科学的。实际上，Python拥有最好的机器学习和数据科学库集合，如TensorFlow，Scikit-Learn，Keras，Pandas等等。

#### 1. Python和Java、PHP、C、C#、C++等其他语言的对比？

C 属编译型语言，Python 属解释型语言

#### 2. 简述解释型和编译型编程语言？

在编程时的最大区别是必不必要写一个入口函数，在C语言里是 `main`，而 Python 可以不写

编译型的优点是“静态”，代码不能一行一行编译执行，必须作为整个工程来编译，这样便于类型检查，降低运行时错误率；运行时效率更高，因为编译器可以统筹各个方面，生成更优化的机器指令；一经编译便可直接以机器语言再次执行。

解释型语言的优点是“动态”，代码的每一行可独立执行（代码块除外）。这样就可以灵活地进行实时交互，调整正在运行的程序，进行实时、异步的调试。比如 Python 的 CLI（命令行交互界面）就可以直接输入 Python 代码执行。这是 C 语言这样的编译语言难以做到的（调试模式下可以做到 C 表达式的实时计算，但达不到解释型语言的灵活度）。解释型语言的特性还让其适合做脚本语言。

#### 3. Python解释器种类以及特点？


Python解释器本身也是个程序， 它是解释执行 Python代码的，所以叫解释器。

运行Python程序时，先运行Python解释器，通过这个解释器，读取Python程序文件，这个解释器再以机器指令语言告诉CPU如何去做。

Python是一门解释器语言，代码想运行，必须通过解释器执行，Python存在多种解释器，分别基于不同语言开发，每个解释器有不同的特点，但都能正常运行Python代码，以下是常用的五种Python解释器：

#### CPython
当从Python官方网站下载并安装好Python2.7后，就直接获得了一个官方版本的解释器：CPython，这个解释器是用C语言开发的，所以叫CPython，在命名行下运行python，就是启动CPython解释器，CPython是使用最广的Python解释器。

#### IPython
IPython是基于CPython之上的一个交互式解释器，也就是说，IPython只是在交互方式上有所增强，但是执行Python代码的功能和CPython是完全一样的，好比很多国产浏览器虽然外观不同，但内核其实是调用了IE。

#### PyPy
PyPy是另一个Python解释器，它的目标是执行速度，PyPy采用JIT技术，对Python代码进行动态编译，所以可以显著提高Python代码的执行速度。

#### Jython
Jython是运行在Java平台上的Python解释器，可以直接把Python代码编译成Java字节码执行。

#### IronPython
IronPython和Jython类似，只不过IronPython是运行在微软.Net平台上的Python解释器，可以直接把Python代码编译成.Net的字节码。

在Python的解释器中，使用广泛的是CPython，对于Python的编译，除了可以采用以上解释器进行编译外，技术高超的开发者还可以按照自己的需求自行编写Python解释器来执行Python代码，十分的方便!

#### 4. 位和字节的关系？

位（bit） 来自英文bit，音译为“比特”，表示二进制位。位是计算机内部数据储存的最小单位。

字节（byte） 字节来自英文Byte，音译为“拜特”，习惯上用大写的“B”表示。 字节是计算机中数据处理的基本单位。计算机中以字节为单位存储和解释信息，规定一个字节由八个二进制位构成，即1个字节等于8个比特（1Byte=8bit）。

#### 5. b、B、KB、MB、GB 的关系？
1字节（Byte)＝8字位＝8个二进制数

1字位(bit)＝1个二进制数

1B=8b

1KB=1024B

1MB=1024KB

1GB=1024MB

#### 6. 请至少列举5个 PEP8 规范（越多越好）。
这是一份关于一致性的风格指南。这份风格指南的风格一致性是非常重要的。更重要的是项目的风格一致性。在一个模块或函数的风格一致性是最重要的。这里提供的指导原则主要用于提升代码的可读性，使得在大量的Python代码中保持一致。
#### 英文版 https://www.python.org/dev/peps/pep-0008/
#### 中文版 https://www.cnblogs.com/bymo/p/9567140.html#_label0

#### 7. 进制转换
![](https://user-images.githubusercontent.com/45193052/79933752-73680300-8483-11ea-86f1-c86c34d4d2bd.jpg)

#### 8. 编写一个函数实现将IP地址(10.3.9.12)转换成一个整数。
 #### 10           00001010
 #### 3            00000011
 #### 9            00001001
 #### 12           00001100
#### 再将以上二进制拼接起来计算十进制结果：00001010 00000011 00001001 00001100 = ？
```ip = "10.3.9.12"
L = ip.split(".")
temp = []
for i in L:
    t = bin(int(i))
    t = t.replace("0b", "")
    temp.append(t)
for i in range(len(temp)):
    if len(temp[i]) < 8:
        temp[i] = "0"*(8-len(temp[i])) + temp[i]
res = "".join(temp)
print(int(res, 2))
```
#### 9. Python递归的最大层数？
Python的最大递归层数是可以设置的,默认的在window上的最大递归层数是998
可以通过sys.setrecursionlimit()进行设置,但是一般默认不会超过3925-3929这个范围。

#### 10. 求结果：
```
v1 = 1 or 3
v2 = 1 and 3
v3 = 0 and 2 and 1
v4 = 0 and 2 or 1
v5 = 0 and 2 or 1 or 4
v6 = 0 or False and 1

print(v1)  # 1
print(v2)  # 3
print(v3)  # 0
print(v4)  # 1
print(v5)  # 1
print(v6)  # False
```
#### 解释
1.and的优先级要大于or<br/>
2.a and b语句的输出全看a的Boolean值，如果a为True，输出b；反之，如果a为False，输出a<br/>
3.a or b语句的输出也全看a的Boolean值，如果a为True，输出a；反之，如果a为False，输出b<br/>

#### 11. ascii、unicode、utf-8、gbk 区别？

计算机中储存的信息都是用二进制数表示的；而我们在屏幕上看到的英文、汉字等字符是二进制数转换之后的结果。通俗的说，按照何种规则将字符存储在计算机中，如'a'用什么表示，称为"编码"；反之，将存储在计算机中的二进制数解析显示出来，称为"解码"，如同密码学中的加密和解密。在解码过程中，如果使用了错误的解码规则，则导致'a'解析成'b'或者乱码。

**字符集（Charset）**<br/>
是一个系统支持的所有抽象字符的集合。字符是各种文字和符号的总称，包括各国家文字、标点符号、图形符号、数字等。

**字符编码（Character Encoding）**<br/>
是一套法则，使用该法则能够对自然语言的字符的一个集合（如字母表或音节表），与其他东西的一个集合（如号码或电脉冲）进行配对。即在符号集合与数字系统之间建立对应关系，它是信息处理的一项基本技术。通常人们用符号集合（一般情况下就是文字）来表达信息。而以计算机为基础的信息处理系统则是利用元件（硬件）不同状态的组合来存储和处理信息的。元件不同状态的组合能代表数字系统的数字，因此字符编码就是将符号转换为计算机可以接受的数字系统的数，称为数字代码。

**常见字符集名称**<br/>
ASCII字符集、GB2312字符集、BIG5字符集、GB18030字符集、Unicode字符集等。计算机要准确的处理各种字符集文字，需要进行字符编码，以便计算机能够识别和存储各种文字。

**ASCII 码**<br/>
我们知道，计算机内部，所有信息最终都是一个二进制值。每一个二进制位（bit）有0和1两种状态，因此八个二进制位就可以组合出256种状态，这被称为一个字节（byte）。也就是说，一个字节一共可以用来表示256种不同的状态，每一个状态对应一个符号，就是256个符号，从00000000到11111111。

上个世纪60年代，美国制定了一套字符编码，对英语字符与二进制位之间的关系，做了统一规定。这被称为 ASCII 码，一直沿用至今。

ASCII 码一共规定了128个字符的编码，比如空格SPACE是32（二进制00100000），大写的字母A是65（二进制01000001）。这128个符号（包括32个不能打印出来的控制符号），只占用了一个字节的后面7位，最前面的一位统一规定为0。

**Unicode**<br/>
正如上一节所说，世界上存在着多种编码方式，同一个二进制数字可以被解释成不同的符号。因此，要想打开一个文本文件，就必须知道它的编码方式，否则用错误的编码方式解读，就会出现乱码。为什么电子邮件常常出现乱码？就是因为发信人和收信人使用的编码方式不一样。

可以想象，如果有一种编码，将世界上所有的符号都纳入其中。每一个符号都给予一个独一无二的编码，那么乱码问题就会消失。这就是 Unicode，就像它的名字都表示的，这是一种所有符号的编码。

Unicode 当然是一个很大的集合，现在的规模可以容纳100多万个符号。每个符号的编码都不一样，比如，U+0639表示阿拉伯字母Ain，U+0041表示英语的大写字母A，U+4E25表示汉字严。具体的符号对应表，可以查询unicode.org，或者专门的汉字对应表。

**Unicode 的问题**<br/>
需要注意的是，Unicode 只是一个符号集，它只规定了符号的二进制代码，却没有规定这个二进制代码应该如何存储。

比如，汉字严的 Unicode 是十六进制数4E25，转换成二进制数足足有15位（100111000100101），也就是说，这个符号的表示至少需要2个字节。表示其他更大的符号，可能需要3个字节或者4个字节，甚至更多。

这里就有两个严重的问题，第一个问题是，如何才能区别 Unicode 和 ASCII ？计算机怎么知道三个字节表示一个符号，而不是分别表示三个符号呢？第二个问题是，我们已经知道，英文字母只用一个字节表示就够了，如果 Unicode 统一规定，每个符号用三个或四个字节表示，那么每个英文字母前都必然有二到三个字节是0，这对于存储来说是极大的浪费，文本文件的大小会因此大出二三倍，这是无法接受的。

它们造成的结果是：1）出现了 Unicode 的多种存储方式，也就是说有许多种不同的二进制格式，可以用来表示 Unicode。2）Unicode 在很长一段时间内无法推广，直到互联网的出现。

**UTF-8**<br/>
互联网的普及，强烈要求出现一种统一的编码方式。UTF-8 就是在互联网上使用最广的一种 Unicode 的实现方式。其他实现方式还包括 UTF-16（字符用两个字节或四个字节表示）和 UTF-32（字符用四个字节表示），不过在互联网上基本不用。重复一遍，这里的关系是，UTF-8 是 Unicode 的实现方式之一。

UTF-8 最大的一个特点，就是它是一种变长的编码方式。它可以使用1~4个字节表示一个符号，根据不同的符号而变化字节长度。

UTF-8 的编码规则很简单，只有二条：

1）对于单字节的符号：字节的第一位设为0，后面7位为这个符号的 Unicode 码。因此对于英语字母，UTF-8 编码和 ASCII 码是相同的；
2）对于n字节的符号（n > 1）：第一个字节的前n位都设为1，第n + 1位设为0，后面字节的前两位一律设为10。剩下的没有提及的二进制位，全部为这个符号的 Unicode 码。

**gbk**<br/>
是中文的字符编码，用2个字节代表一个字符

#### 参考 https://zhuanlan.zhihu.com/p/38333902

#### 12. 字节码和机器码的区别？
字节码目的是方便跨平台使用。
Python有许多不同IDE（对应不同编译器），也能在许多不同平台使用，因此：
Python IDE的编译器把source code编译成Bytecode而不需要理会平台。
Python虚拟机把Bytecode转换成machine code而不需要理会Python的IDE环境
https://medium.com/@rahul77349/machine-code-vs-byte-code-vs-object-code-vs-source-code-vs-assembly-code-812c9780f24c

#### 13. 三元运算规则以及应用场景？
三元运算又称三目运算，是对简单的条件语句的简写，如：<br/>
简单条件语句
```
1 if 条件成立:
2     val = 1
3 else:
4     val = 2
```
改成三元运算：
```
val = 1 if 条件成立 else 2
```

#### 14. 列举 Python2和Python3的区别？
https://www.zhihu.com/question/19698598/answer/206703788

#### 15. 用一行代码实现数值交换：
```
a = 1
b = 2
a, b = b, a
```

#### 16. Python3和Python2中 int 和 long的区别？
python3里面没有long类型，只有int类型

#### 17. xrange和range的区别？
range返回的是一个list对象，而xrange返回的是一个生成器对象(xrange object)。<br/>
xrange则不会直接生成一个list，而是每次调用返回其中的一个值，内存空间使用极少，因而性能非常好。<br/>
Python 3.x已经去掉xrange，全部用range代替

#### 18. 文件操作时：xreadlines和readlines的区别？
python3已经没有这个xreadlines的方法了

xreadlines返回的是一个生成器类型,python3已经没有改方法.
readlines返回的是一个列表: [‘第一行\n’, ‘第二行\n’, ‘第三行’]

这俩的区别类似于xrange和range，在使用的时候感觉不出来区别，但是二者返回值类型不一样，带有x的返回值是生成器，不带的返回值是列表

#### 19. 列举布尔值为False的常见值？

```
print("1. ", bool(0))
print("2. ", bool(-0))
print("3. ", bool(None))
print("4. ", bool())
print("5. ", bool(False))
print("6. ", bool([]))
print("7. ", bool(()))
print("8. ", bool({}))
print("9. ", bool(0j))
print("10. ", bool(0.0))
```
#### 20. 字符串、列表、元组、字典每个常用的5个方法？
字符串：strip(), split(), index(), find(), replace(), count(), startswith(), endswith()<br/>
列表：append(), insert(), extend(), remove(), pop(), reverse()<br/>
元组：len(), max()<br/>
字典：keys(), values(), items(), pop(), get(), len()<br/>

#### 21. lambda表达式格式以及应用场景？
lambda表达式，通常是在需要一个函数，但是又不想费神去命名一个函数的场合下使用，也就是指匿名函数。
```
add = lambda x, y : x+y
print(add(1,2))  # 结果为3
```

#### 22. pass的作用？

1). 空语句 do nothing <br/>
2). 保证格式完整 <br/>
3). 保证语义完整 <br/>

#### 23. *arg和**kwarg作用
https://www.jianshu.com/p/e0d4705e8293

#### 24. is和==的区别
id就是对象地址，可以通过内置函数id()查看对象引用的地址。<br/>
判断a is b的时候，实际上比较的是id(a)==id(b)。<br/>
写成a==b时候，实际上比较的是id(a)这个地址指向的值是不是和id(b)这个地址指向值一样。

#### 25. 简述Python的深浅拷贝以及应用场景？
https://www.cnblogs.com/doublexi/p/8745792.html

#### 26. Python垃圾回收机制？
https://zhuanlan.zhihu.com/p/62282961<br/>
https://www.cnblogs.com/libochou/p/10150048.html

#### 27. 求结果 
```v = dict.fromkeys([ 'k1' , 'k2' ],[])
v['k1'].append(666)
print(v)  # 结果等于{'k1': [666],'k2': [666]}
v['k1'] = 777
print(v)  # 结果等于{'k1': 777,'k2': [666]}
# 因为value是可变对象，并且使用append来添加元素，所有value的对象引用不变。
```

#### 28. 求结果
```
def num():
    return [lambda x:i*x for i in range(4)]  # 生成4个匿名函数
print([m(2) for m in num()])  # 结果是[6, 6, 6, 6]
# 将return返回生成器表达式就返回[0,2,4,6]
```

#### 29. 列举常见的内置函数？
len, bin, hex, oct, dir, max, min, type, int

#### 30. filter、map、reduce的作用？
(略)

#### 31. 一行代码实现9*9乘法表 
```
print('\n'.join([' '.join([f'{y} * {x} = {x * y}' for y in range(1, x+1)]) for x in range(1,10)]))

# 先确定9*9乘法表的形式
# 通过观察，从上到下，从左到右构造（第一个for循环是每行从左到右，第二个for循环是从上到下每一行）
```

#### 32. 如何安装第三方模块？以及用过哪些第三方模块？
使用官方推荐的setuptools的包管理工具，easy -- install和pip。<br/>
Tkinter, urllib, math, pandas模块等

#### 33. 至少列举8个常用模块都有那些？
sys, Matplotlib, urllib, scrapy, random, re, sys, os, pandas, numpy

#### 34.re的match和search区别？
https://zhidao.baidu.com/question/1991735811507417747.html

#### 35. 什么是正则的贪婪匹配？
尽可能的去匹配符合规则的字符，非贪婪模式后面加？（尽可能少的匹配）

#### 36. 求结果：a.[i % 2 for i in range(10)]  b.(i % 2 for i in range(10))
a = [0, 1, 0, 1, 0, 1, 0, 1, 0, 1]<br/>
2、b = 是生成器表达式（generator）

#### 37. 求结果：a. 1 or 2 b. 1 and 2 c. 1 < (2==2) d. 1 < 2 == 2
a = 1<br/>
b = 2<br/>
c = False
d = True

#### 38. def func(a, b=[]) 这种写法有什么坑？
https://www.cnblogs.com/zhuifeng-mayi/p/9201047.html

#### 39. 如何实现 “1, 2, 3” 变成 ['1', '2', '3'] ?
```
s = "1,2,3"
res = s.split(",")
print(res)
```

#### 40. 如何实现['1', '2', '3']变成[1, 2, 3] ?
（略）

#### 41. 比较：a = [1, 2, 3] 和 b1 = [(1), (2), (3)] 以及 b2 = [(1,),(2,),(3,)] 的区别？
1、a和b相同<br/>
2、b1表示的列表元素为整数，b2表示的是列表元素是元祖

#### 42. 如何用一行代码生成[1,4,9,16,25,36,49,64,81,100] ?
···
print([x**2 for x in range(1,11)])
···

#### 43. 一行代码实现删除列表中重复的值?
使用list（set（））

#### 44. 如何在函数中设置一个全局变量？
Global变量名

#### 45. logging模块的作用？以及应用场景？
https://zhuanlan.zhihu.com/p/69071435

#### 46. 请用代码简答实现stack
https://www.cnblogs.com/zhuifeng-mayi/p/9215514.html

#### 47. 常用字符串格式化哪几种？
https://www.cnblogs.com/zhuifeng-mayi/p/9215546.html

#### 48. 简述 生成器、迭代器、可迭代对象 以及应用场景？
https://zhuanlan.zhihu.com/p/84548471
https://www.zhihu.com/question/20829330/answer/133606850

#### 49. 用Python实现一个二分查找的函数。
https://blog.csdn.net/weixin_30379531/article/details/98459117
```
def binary_search(s, target):
    s = sorted(s)
    print(s)
    start = 0
    end = len(s) - 1
    while end - start >= 0:
        
        mid = (end + start)//2
        
        if s[mid] == target:
            return mid
        elif s[mid] > target:
            end -= 1
        else:
            start += 1
    return -1

s = [2,4,2,5,3,1]
target = 2
res = binary_search(s, target)
print(res)  # 返回目标的index
```

#### 50. 谈谈你对闭包的理解？
https://www.cnblogs.com/petrolero/p/9794920.html<br/>
https://www.zhihu.com/question/51402215/answer/556617311<br/>
https://zhuanlan.zhihu.com/p/64931025

#### 51. os和sys模块的作用？
https://blog.csdn.net/CHERISHGF/article/details/105299681

#### 52. 如何生成一个随机数？
使用random模块

#### 53. 如何使用Python删除一个文件？
os.remove(path),删除文件path。如果path是一个目录，抛出osError错误。如果要删除目录，请使用rmdir（）方法。

#### 54. 谈谈你对面向对象的理解？
https://www.cnblogs.com/zhuifeng-mayi/p/9221455.html

#### 55. Python面向对象中的继承有什么特点？
https://www.cnblogs.com/HenryWEI/p/9663629.html
https://www.cnblogs.com/zhuifeng-mayi/p/9221479.html

#### 56. 面向对象深度优先和广度优先是什么？
https://zhuanlan.zhihu.com/p/24986203
https://blog.csdn.net/CHERISHGF/article/details/105300072

#### 57. 面向对象中super的作用？
https://blog.csdn.net/weixin_34341229/article/details/93408916

#### 58. 是否使用过functools中的函数？其作用是什么？











