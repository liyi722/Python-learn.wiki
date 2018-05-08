#!/usr/bin/env python3

item_one=1
item_two=2
item_three=3

total = item_one + \
        item_two + \
        item_three
print (total)

'''
python中单引号和双引号使用完全相同。
使用三引号(或)可以指定一个多行字符串。
转义符 '\'
反斜杠可以用来转义，使用r可以让反斜杠不发生转义。。 如 r"this is a line with \n" 则\n会显示，并不是换行。
按字面意义级联字符串，如"this " "is " "string"会被自动转换为this is string。
字符串可以用 + 运算符连接在一起，用 * 运算符重复。'''


str='Runoob'

print(str)                 # 输出字符串
print(str[0:-1])           # 输出第一个到倒数第二个的所有字符
print(str[0])              # 输出字符串第一个字符
print(str[2:5])            # 输出从第三个开始到第五个的字符
print(str[2:])             # 输出从第三个开始的后的所有字符
print(str * 2)             # 输出字符串两次
print(str + ',你好')        # 连接字符串

print('------------------------------')

print('hello\nrunoob')      # 使用反斜杠(\)+n转义特殊字符
print(r'hello\nrunoob')     # 在字符串前面添加一个 r，表示原始字符串，不会发生转义

a=int(input('请输入：'))

x="a"
y="b"
# 换行输出
print( x )
print( y )

print('---------')
# 不换行输出
print( x, end=" " )
print( y, end=" " )
print()
a, b, c, d = '李艺', 2, 3, 4

'''
Python3 中有六个标准的数据类型：

Number（数字）
String（字符串）
List（列表）
Tuple（元组）
Sets（集合）
Dictionary（字典)'''

a = 111
isinstance(a, int) #判断类型
type(a)

#数值的除法（/）总是返回一个浮点数，要获取整数使用//操作符


#字符型
#Python中的字符串用单引号(')或双引号(")括起来，同时使用反斜杠(\)转义特殊字符
#字符串截取格式  变量[头下标:尾下标]
'''
#List（列表）
List（列表） 是 Python 中使用最频繁的数据类型。
列表可以完成大多数集合类的数据结构实现。列表中元素的类型可以不相同，它支持数字，字符串甚至可以包含列表（所谓嵌套）。
列表是写在方括号([])之间、用逗号分隔开的元素列表。
和字符串一样，列表同样可以被索引和截取，列表被截取后返回一个包含所需元素的新列表。
列表截取的语法格式如下：
变量[头下标:尾下标]
索引值以 0 为开始值，-1 为从末尾的开始位置。
加号（+）是列表连接运算符，星号（*）是重复操作。如下实例：'''
list = ['abcd', 786, 2.23, 'runoob', 70.2]
tinylist = [123, 'runoob']

print(list)  # 输出完整列表
print(list[0])  # 输出列表第一个元素
print(list[1:3])  # 从第二个开始输出到第三个元素
print(list[2:])  # 输出从第三个元素开始的所有元素
print(tinylist * 2)  # 输出两次列表
print(list + tinylist)  # 连接列表

'''Tuple（元组）
元组（tuple）与列表类似，不同之处在于元组的元素不能修改。元组写在小括号(())里，元素之间用逗号隔开。'''
tuple = ('abcd', 786, 2.23, 'runoob', 70.2)
tinytuple = (123, 'runoob')

print(tuple)  # 输出完整元组
print(tuple[0])  # 输出元组的第一个元素
print(tuple[1:3])  # 输出从第二个元素开始到第三个元素
print(tuple[2:])  # 输出从第三个元素开始的所有元素
print(tinytuple * 2)  # 输出两次元组
print(tuple + tinytuple)  # 连接元组


'''Set（集合）
集合（set）是一个无序不重复元素的序列。
基本功能是进行成员关系测试和删除重复元素。
可以使用大括号 { } 或者 set() 函数创建集合，注意：创建一个空集合必须用 set() 而不是 { }，因为 { } 是用来创建一个空字典。
创建格式：
parame = {value01,value02,...}
或者
set(value)'''

student = {'Tom', 'Jim', 'Mary', 'Tom', 'Jack', 'Rose'}

print(student)  # 输出集合，重复的元素被自动去掉

# 成员测试
if 'Rose' in student:
        print('Rose 在集合中')
else:
        print('Rose 不在集合中')

# set可以进行集合运算
a = set('abracadabra')
b = set('alacazam')

print(a)

print(a - b)  # a和b的差集

print(a | b)  # a和b的并集

print(a & b)  # a和b的交集

print(a ^ b)  # a和b中不同时存在的元素

'''Dictionary（字典）
字典（dictionary）是Python中另一个非常有用的内置数据类型。
列表是有序的对象集合，字典是无序的对象集合。两者之间的区别在于：字典当中的元素是通过键来存取的，而不是通过偏移存取。
字典是一种映射类型，字典用"{ }"标识，它是一个无序的键(key) : 值(value)对集合。
键(key)必须使用不可变类型。
在同一个字典中，键(key)必须是唯一的'''

var1 = 'Hello World!'
var2 = "Runoob"

print("var1[0]: ", var1[0])
print("var2[1:5]: ", var2[1:5]) #前包后不包

var1 = 'Hello World!'

print("已更新字符串 : ", var1[:8] + 'Runoob!')
'''
#\(在行尾时)	续行符
\\	反斜杠符号
\'	单引号
\"	双引号
\a	响铃
\b	退格(Backspace)
\e	转义
\000	空
\n	换行
\v	纵向制表符
\t	横向制表符
\r	回车
\f	换页
\oyy	八进制数，yy代表的字符，例如：\o12代表换行
\xyy	十六进制数，yy代表的字符，例如：\x0a代表换行
\other	其它的字符以普通格式输出
'''

a = "Hello"
b = "Python"

print("a + b 输出结果：", a + b) #a + b 输出结果： HelloPython
print("a * 2 输出结果：", a * 2) #a * 2 输出结果： HelloHello
print("a[1] 输出结果：", a[1])   #  a[1] 输出结果： e
print("a[1:4] 输出结果：", a[1:4])   #a[1:4] 输出结果： ell

if ("H" in a):
        print("H 在变量 a 中")
else:
        print("H 不在变量 a 中")

if ("M" not in a):
        print("M 不在变量 a 中")
else:
        print("M 在变量 a 中")

print(r'\n') # \n
print(R'\n') # \n

print ("我叫%s今年%f岁!" % ('小明', 10.5))

'''
      %c	 格式化字符及其ASCII码
      %s	 格式化字符串
      %d	 格式化整数
      %u	 格式化无符号整型
      %o	 格式化无符号八进制数
      %x	 格式化无符号十六进制数
      %X	 格式化无符号十六进制数（大写）
      %f	 格式化浮点数字，可指定小数点后的精度
      %e	 用科学计数法格式化浮点数
      %E	 作用同%e，用科学计数法格式化浮点数
      %g	 %f和%e的简写
      %G	 %f 和 %E 的简写
      %p	 用十六进制数格式化变量的地址
      *	定义宽度或者小数点精度
      -	用做左对齐
      +	在正数前面显示加号( + )
      <sp>	在正数前面显示空格
      #	在八进制数前面显示零('0')，在十六进制前面显示'0x'或者'0X'(取决于用的是'x'还是'X')
      0	显示的数字前面填充'0'而不是默认的空格
      %	'%%'输出一个单一的'%'
      (var)	映射变量(字典参数)
      m.n.	m 是显示的最小总宽度,n 是小数点后的位数(如果可用的话)
'''

#Python3 列表
print(x, end=" ")
'''以空格结尾'''

for i in [1,2,3]:
        print(i,end='sss')

a = ['a', 'b', 'c']
n = [1, 2, 3]
x = [a, n]
x
x[0][1] # b

'''
1	len(list)
列表元素个数
2	max(list)
返回列表元素最大值
3	min(list)
返回列表元素最小值
4	list(seq)
将元组转换为列表

1	list.append(obj)
在列表末尾添加新的对象
2	list.count(obj)
统计某个元素在列表中出现的次数
3	list.extend(seq)
在列表末尾一次性追加另一个序列中的多个值（用新列表扩展原来的列表）
4	list.index(obj)
从列表中找出某个值第一个匹配项的索引位置
5	list.insert(index, obj)
将对象插入列表
6	list.pop(obj=list[-1])
移除列表中的一个元素（默认最后一个元素），并且返回该元素的值
7	list.remove(obj)
移除列表中某个值的第一个匹配项
8	list.reverse()
反向列表中元素
9	list.sort([func])
对原列表进行排序
10	list.clear()
清空列表
11	list.copy()
复制列表
'''

#Python3 元组
'''
Python 的元组与列表类似，不同之处在于元组的元素不能修改。
元组使用小括号，列表使用方括号。
元组创建很简单，只需要在括号中添加元素，并使用逗号隔开即可。
'''

tup1 = ('Google', 'Runoob', 1997, 2000)
tup2 = (1, 2, 3, 4, 5, 6, 7 )

print ("tup1[0]: ", tup1[0])
print ("tup2[1:5]: ", tup2[1:5])

#tuple(seq)  将列表转换为元组


#Python3 字典
'''
字典是另一种可变容器模型，且可存储任意类型对象。
字典的每个键值(key=>value)对用冒号(:)分割，每个对之间用逗号(,)分割，整个字典包括在花括号({})中 ,格式如下所示：
d = {key1 : value1, key2 : value2 }
'''

dict = {'Alice': '2341', 'Beth': '9102', 'Cecil': '3258'}

#end 关键字
#关键字end可以用于将结果输出到同一行，或者在输出的末尾添加不同的字符，实例如下：

#!/usr/bin/python3

# Fibonacci series: 斐波纳契数列
# 两个元素的总和确定了下一个数
a, b = 0, 1
while b < 1000:
    print(b, end=',')
    a, b = b, a+b

age = int(input("请输入你家狗狗的年龄: "))
print("")
if age < 0:
        print("你是在逗我吧!")
elif age == 1:
        print("相当于 14 岁的人。")
elif age == 2:
        print("相当于 22 岁的人。")
elif age > 2:
        human = 22 + (age - 2) * 5
        print("对应人类年龄: ", human)

### 退出提示
input("点击 enter 键退出")

import random


'''猜数字游戏'''

import random
numb=random.randint(1,100)
gusee=int(input("你猜是几呢"))
if gusee==numb:
        print("恭喜你答对了,真实数字是：",numb)
elif gusee>numb:
        print("你回答的有点高哦")
        gusee = int(input("再猜一下"))
else  gusee<numb:
        print("你回答的有点低哦")
        gusee = int(input("再猜一下"))


#for 语句
#Python for循环可以遍历任何序列的项目，如一个列表或者一个字符串。

#for循环的一般格式如下：

for <variable> in <sequence>:
    <statements>
else:
    <statements>


#for 实例中使用了 break 语句，break 语句用于跳出当前循环体：

# !/usr/bin/python3

sites = ["Baidu", "Google", "Runoob", "Taobao"]
for site in sites:
        if site == "Runoob":
                print("菜鸟教程!")
                break
        else:
                print("循环数据 " + site)
else:
        print("没有循环数据!")
print("完成循环!")

#break 语句可以跳出for 和 while 的循环体。如果你从 for 或 while 循环中终止，任何对应的循环 else 块将不执行。 实例如下：

# !/usr/bin/python3

for letter in 'Runoob':  # 第一个实例
        if letter == 'b':
                break
        print('当前字母为 :', letter)

var = 10  # 第二个实例
while var > 0:
        print('当期变量值为 :', var)
        var = var - 1
        if var == 5:
                break

print("Good bye!")

#continue语句被用来告诉Python跳过当前循环块中的剩余语句，然后继续进行下一轮循环。
car=0
for letter in 'Runoob':  # 第一个实例
        if letter == 'o':  # 字母为 o 时跳过输出
                print(car)
                car +=1
                continue
        print('当前字母 :', letter)
        print(car)

var = 10  # 第二个实例
while var > 0:
        var = var - 1
        if var == 5:  # 变量为 5 时跳过输出
                continue
        print('当前变量值 :', var)
print("Good bye!")

#Python pass是空语句，是为了保持程序结构的完整性。

#pass 不做任何事情，一般用做占位语句，如下实例

for letter in 'Runoob':
        if letter == 'o':
                pass
                print('执行 pass 块')
        print('当前字母 :', letter)

print("Good bye!")

'''
定义一个函数
你可以定义一个由自己想要功能的函数，以下是简单的规则：

函数代码块以 def 关键词开头，后接函数标识符名称和圆括号 ()。
任何传入参数和自变量必须放在圆括号中间，圆括号之间可以用于定义参数。
函数的第一行语句可以选择性地使用文档字符串—用于存放函数说明。
函数内容以冒号起始，并且缩进。
return [表达式] 结束函数，选择性地返回一个值给调用方。不带表达式的return相当于返回 None。
'''
def 函数名（参数列表）:
    函数体

def area(width, height):
    return print('这是啥',width,'乘以',height,'等于',width*height)

'''
参数
以下是调用函数时可使用的正式参数类型：
1)必需参数:必需参数须以正确的顺序传入函数。调用时的数量必须和声明时的一样。
2)关键字参数:关键字参数和函数调用关系紧密，函数调用使用关键字参数来确定传入的参数值。使用关键字参数允许函数调用时参数的顺序与声明时不一致，因为 Python 解释器能够用参数名匹配参数值。
3)默认参数：调用函数时，如果没有传递参数，则会使用默认参数。
4)不定长参数：可能需要一个函数能处理比当初声明时更多的参数。这些参数叫做不定长参数，和上述2种参数不同，声明时不会命名。基本语法如下：
def functionname([formal_args,] *var_args_tuple ):
   "函数_文档字符串"
   function_suite
   return [expression]
加了星号（*）的变量名会存放所有未命名的变量参数。如果在函数调用时没有指定参数，它就是一个空元组。我们也可以不向函数传递未命名的变量。
'''
#关键字参数方式
def printinfo(name, age):
        "打印任何传入的字符串"
        print("名字: ", name)
        print("年龄: ", age)
        return


# 调用printinfo函数
printinfo(age=50, name="runoob")

#默认参数
# 可写函数说明
def printinfo(name, age=35):  #默认age=35
        "打印任何传入的字符串"
        print("名字: ", name)
        print("年龄: ", age)
        return


# 调用printinfo函数
printinfo(age=50, name="runoob")
print("------------------------")
printinfo(name="谁")

#不定长参数
# 可写函数说明
def printinfo(arg1, *vartuple):
        "打印任何传入的参数"
        print("输出: ")
        print(arg1)
        for var in vartuple:
                print(var)
        return


# 调用printinfo 函数
printinfo(10)
printinfo(70, 60, 50)
'''
ist.append(x)	把一个元素添加到列表的结尾，相当于 a[len(a):] = [x]。
list.extend(L)	通过添加指定列表的所有元素来扩充列表，相当于 a[len(a):] = L。
list.insert(i, x)	在指定位置插入一个元素。第一个参数是准备插入到其前面的那个元素的索引，例如 a.insert(0, x) 会插入到整个列表之前，而 a.insert(len(a), x) 相当于 a.append(x) 。
list.remove(x)	删除列表中值为 x 的第一个元素。如果没有这样的元素，就会返回一个错误。
list.pop([i])	从列表的指定位置移除元素，并将其返回。如果没有指定索引，a.pop()返回最后一个元素。元素随即从列表中被移除。（方法中 i 两边的方括号表示这个参数是可选的，而不是要求你输入一对方括号，你会经常在 Python 库参考手册中遇到这样的标记。）
list.clear()	移除列表中的所有项，等于del a[:]。
list.index(x)	返回列表中第一个值为 x 的元素的索引。如果没有匹配的元素就会返回一个错误。
list.count(x)	返回 x 在列表中出现的次数。
list.sort()	对列表中的元素进行排序。
list.reverse()	倒排列表中的元素。
list.copy()	返回列表的浅复制，等于a[:]。
'''










