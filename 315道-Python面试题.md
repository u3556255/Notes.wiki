#### 0. 为什么学习Python？
#### 1. 数据科学
这是许多程序员学习Python的一个最大的原因。是什么让Python成为数据科学和机器学习的首选语言？不久之前R语言不是最好的吗？我认为Python提供关于AI、DataScience、机器学习PyBrain，NumPy和PyMySQL的库和框架就是其中一个原因。

#### 2.机器学习
这也是为什么程序员学习Python的另一个原因。

#### 3.网站开发
优质的开发是学习Python的另一个原因。它提供了许多好的库和框​​架，例如Django和Flask使Web开发变得非常简单。PHP中需要花费数小时的任务可以在几分钟内完成。Python也被用于网络爬虫。像Reddit这样互联网上的一些流行网站是使用Python构建的。

#### 4.库和框架
Python有满足不同需求的库。Django和Flask是Web开发中最受欢迎的两个，而NumPy和SciPy是用于数据科学的。实际上，Python拥有最好的机器学习和数据科学库集合，如TensorFlow，Scikit-Learn，Keras，Pandas等等。

####4. 库和框架
Python有满足不同需求的库。Django和Flask是Web开发中最受欢迎的两个，而NumPy和SciPy是用于数据科学的。实际上，Python拥有最好的机器学习和数据科学库集合，如TensorFlow，Scikit-Learn，Keras，Pandas等等。

作者：阿里云云栖号
链接：https://www.zhihu.com/question/25627959/answer/549000582
来源：知乎
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
#### 1. 数据科学
这是许多程序员在2018年学习Python的一个最大的原因。是什么让Python成为数据科学和机器学习的首选语言？不久之前R语言不是最好的吗？我认为Python提供关于AI、DataScience、机器学习PyBrain，NumPy和PyMySQL的库和框架就是其中一个原因。

#### 2. 机器学习
这也是为什么程序员在2018年学习Python的另一个原因。

####3. 网站开发
优质的开发是学习Python的另一个原因。它提供了许多好的库和框​​架，例如Django和Flask使Web开发变得非常简单。PHP中需要花费数小时的任务可以在几分钟内完成。Python也被用于网络爬虫。像Reddit这样互联网上的一些流行网站是使用Python构建的。

#### 6. 库和框架
Python有满足不同需求的库。Django和Flask是Web开发中最受欢迎的两个，而NumPy和SciPy是用于数据科学的。实际上，Python拥有最好的机器学习和数据科学库集合，如TensorFlow，Scikit-Learn，Keras，Pandas等等。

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
当从Python官方网站下载并安装好Python2.7后，就直接获得了一个官方版本的解释器：Cpython，这个解释器是用C语言开发的，所以叫CPython，在命名行下运行python，就是启动CPython解释器，CPython是使用最广的Python解释器。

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

