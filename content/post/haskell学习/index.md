+++
author = 'libo'
date = '2025-04-29T10:58:01+08:00'
draft = false
math = true
title = 'Haskell学习'
image = 'img.png'
+++

 [![Join the chat at https://gitter.im/autumnai/leaf](https://img.shields.io/badge/gitter-join%20chat-brightgreen.svg)](https://gitter.im/autumnai/leaf?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) 



haskell一种基于算子思想（functional）编程语言,以前我也设想过一种基于算子思想的编程语言，因为数学中所有空间集合的作用都可以理解为算子



学习haskell要避免工程繁杂概念的弊端，有时努力回想以前的数学概念代替工程概念是有好处的，首先工程概念名词繁杂不长久，而数学是所有学科(除了哲学)最长久的学科。(这种长久性是“知识成立”的时间)

比如手机cpu的架构和勾股定理，勾股定理在欧式几何中成立，之后发现在其他几何中不成立，而手机cpu的架构只是工程架构，几个月后就发生改变或者优化。所以勾股定理比c语言，计算机，鸿霥，甚至牛顿力学还要长久，那么为什么不学习寿命更长久的知识而要学习繁杂短暂的知识?

可以说未来属于算子类型语言cop,haskell，而不是工程类语言c,c++,java,python...

<!--more-->

使用haskell不应关注效率，而是思想。计算机专业大量人士进入haskell语言领域，它们给haskell语言带来了实践能力的同时也给haskell语言带来了计算机工程行业的弊端:行业术语的工程化，繁杂化，不严谨化。本文是用数学的概念统一解释haskell的概念，希望给数学专业的人免去繁杂和不严谨的工程概念。

*万物皆算子*，这样就不用记什么高阶函数，数据结构，递归数据结构，柯里化之类的概念。



自带的算子

| 算子          | 含义                                                         |
| ------------- | ------------------------------------------------------------ |
| :t a          | a的类型                                                      |
| ==            | 是否等于，返回True False                                     |
| /=            | 是否不等于                                                   |
| :l hello      | 加载hello.hs文件                                             |
| a ^ b         | 返回a的b次方                                                 |
| <=            |                                                              |
| >=            |                                                              |
| mod           | 取余                                                         |
| div           | 整除                                                         |
| even a        | a是否是偶数                                                  |
| odd a         | a是否是奇数                                                  |
| `(.)` 和 `($)` | `(.) :: (b -> c) -> (a -> b) -> a -> c` 是函数复合；`($) :: (a -> b) -> a -> b` 是函数应用。 |
| `take n` | 取出列表的前 `n` 个元素 |
| map a [1,2..] | 一种经典用法 map (*) [1,2..]                                 |
| \             | lambda算子,比如(\xs -> length xs > 15),xs是参数，length xs > 15是body |
| 3             | 数字3也是算子，它是常量算子                                  |
| &&            |                                                              |
| \|\|          |                                                              |
| not           |                                                              |
| cos           |                                                              |
| sin           |                                                              |
| acos          |                                                              |
| asin          |                                                              |

有些算子有歧义可以类似如下调用

```haskell
read "5" :: Int
read "5" :: Integer
read "3.01" :: Float
```

由于-号也是算子,所以-1.0尽量加括号，变成(-1.0)

函数本身也是算子
```haskell
map f []=[]
map f (x:_)=f x:map f _

```
上面的map函数也叫“高阶函数”，但是从万物皆算子的角度看，并不要这种多余概念。

lambda算子举例`\(a,b,c)-> a+b-c`

##### 两个内建的类型

列表:

```haskell
[1,2,3,4]
--还有更简单的表示形式
[1..4]
```

```haskell
head [1..4]
last [1..4]
length [1..4]
maxmum [1..4]
minmum [1..4]
tail [1..4]
[1..4]!!2
```

元组:

```haskell
[(a,b,c) | a<-[1..100],b<-[1..a],c<[1..b],c^2+b^2==a^2]
```

#### 逻辑

```haskell
if var 2==2 then
	putStrLn "oK"
else
	putStrLn "not"
```



#### 模式匹配

模式匹配用来泛化算子的表示能力

```haskell
addVectors ::(Num a)=> (a,a)->(a,a)->(a,a)
addVectors (x1,y1) (x2,y2)=(x1+x2,y1+y2)

---作用在列表的算子
head' :: [a]->a
head' [] =error "cant "
head' (x:x_)=x


```

```haskell
--String也属于列表,其实代码是 type String=[Char],type类似c语言的typedef
capital :: String -> String
capital "" = "empty string"
capital (x:xs) = "the first letter of " ++ x:xs ++ " is " ++ [x]
```



在上面的head'算子定义你肯定觉得haskell是有“潜规则”的，否则它是如何匹配返回列表头部算子的？所以你只能默认并记住这种列表匹配的规则。(也就是在模式匹配中(x:_)表示列表)。

以下算子表示也比较隐蔽

```haskell
--x算子表示：x为常量1
x=1
--- 分别定义了x,y,z:算子，他们是常量
(x,y,z)=(0.1,2,-0.9)
```

上面看到Haskell的模式匹配条件相当松散。当算子定义合适时，如果输入类型不同的参数，它还是能正常运作。

但是当参数的类型差异较大时，模式匹配不能分辨参数的类型，也自然无法使得算子定义可以接受不同类型的参数。这时我们需要针对不同的类型写不同的算子。这样的坏处是算子名不能统一。

针对这种问题，haskell提出类型类的概念（见下）。

haskell的分段函数（类似c语言的case switch）

```haskell
bmiTell weight height 
	| bmi <= 18.5 = "you"
	| bim <= 25.0 = "my"
	| otherwise = "d"
	where bim = weight/height^2
```

如果把条件语句放到后面就更像数学分段函数的表示

分段函数还可以直接用在算子的表达式中

```haskell
fn a= let b |a==1 =0
			| otherwise =1
		in b
```

#### let .. in ..(其中..等于..)

数学中常用的语句 “其中..等于..”。它的表示用来解释in单词后面的式子

#### ... Where ...(其中..等于..)

数学中常用的语句 “其中..等于..”。它的表示用来解释单词where前的式子。

where必须换行并回车，并且where之前的式子必须要是等式

```haskell
[let sq x=x*x in (sq 3,sq 4,sq 5)]
--返回(9,16,25)
let sq x=x*x in [sq 1,sq 2,sq 3]
```

```haskell
a=[sq 3,sq 4,sq 5]
	where sq x=x*

```

where的多个定义使用分号

```haskell
let {a x=g
	where 
		g= p x x;
		p a b =a+b

}
```

如果换a x=g为g,那么编译失败。



##### 两个简单的复合算子

foldr f a [a1,a2...]

上面的算子f是某个算子，如果记这个算子为*,那么结果就是 `a1 * a2 *a3 .... *an * a`

有人翻译成右折叠，这增加了名词学习成本,比较恶心

foldl f a [a1,a2 ...]

上面的算子f是某个算子，如果记这个算子为*,那么结果就是 `a * a1 * a2 *a3 .... *an `

有人翻译成左折叠，这增加了名词学习成本，比较恶心

#### 类型类--算子类

如果你需要一些算子，它能接受的参数是多种类型的。那么你需要定义一个”类型类“（建议改名"函数类"或者“算子类”，因为它的主要作用就是扩展函数或算子的表达力）。



比如我需要==算子，他需要能接受Float,Interger,Char等类型(或者输出为多种类型)。我那么我可以定义Myeq的类型类。

```haskell
data Node a= Cons a (Node a) | NULL 
    deriving (Show)
class Myeq a where
    iseq :: a->a->Bool
instance (Eq a)=>Myeq (Node a) where
--iseq :: (Eq x)=> (Cons x _)->(Cons x _)->Bool
    iseq (Cons x _) (Cons y _)=(x==y)
data Shape= Circle | Rectangle
instance Myeq Shape where
	iseq Circle Rectangle=False
	iseq Rectangle Circle =False
	iseq Circle Circle=True
	iseq Rectangle Rectangle=True


```

故而类型类是为了拓展函数（算子）的泛化能力而存在的。它的核心含义是其下声明的函数(算子)。

#### Module

import qualified Data.Map as M

这是python是一样的

#### 自定义算子类型

```haskell
data Mybool = True | False
```

True是算子，False也是算子，他们都是没有参数的，所以都是常量。Mybool是这两个算子所属的类型。

```haskell
data Shape=Circle Float Float | Rectangel Float Float Float Float
```

上面的Circle和Rectangel是两个算子，Circle作用两个参数,且这两个参数分属Float 类型。Shape则是两个算子所属的类型。

这里要区分值和类型。比如，`Circle` 接受两个 `Float` 值，构造一个 `Shape` 值。类型构造器则可以接受类型参数：

```haskell
data Node a = Cons a (Node a)
```

`Node` 接受类型参数 `a`，得到类型 `Node a`。数据构造器 `Cons` 接受一个 `a` 类型的值和一个 `Node a` 类型的值，返回一个新的 `Node a`。要让 `Node` 成为 `Functor` 的实例，还需要定义如何把函数作用到其中的元素上。

[相关学习笔记](https://www.cnblogs.com/livewithnorest/archive/2012/08/02/2620718.html)

#### 范畴和函子

这里是[范畴和函子定义](https://en.wikipedia.org/wiki/Functor)

##### 范畴

* 范畴 $C$ 包含对象和对象之间的态射。对象 $A$ 到 $B$ 的态射全体记为 $\operatorname{Hom}_C(A,B)$。
* 若 $f:A\to B$、$g:B\to D$，可将它们复合为 $g\circ f:A\to D$。复合满足结合律，每个对象都有恒等态射。固定一个对象时，它到自身的态射在复合下构成幺半群。

<div class="line-diagram">

![范畴中的对象与态射](cate.png)

</div>

##### 函子

从范畴 $C$ 到范畴 $D$ 的协变函子 $F$ 把对象 $A$ 映到对象 $F(A)$，把态射 $f:A\to B$ 映到态射 $F(f):F(A)\to F(B)$，并保持恒等态射与复合：

$$
F(\operatorname{id}_A)=\operatorname{id}_{F(A)},\qquad
F(g\circ f)=F(g)\circ F(f).
$$

<div class="line-diagram">

![函子同时映射对象与态射](functor.png)

</div>

在 Haskell 中，类型构造器 `f` 描述对象的对应关系，`fmap` 描述函数的对应关系。例如，列表构造器把类型 `a` 映到 `[a]`，而 `map` 把函数 `a -> b` 提升为逐个变换元素的函数 `[a] -> [b]`。列表的 `Functor` 实例可写为：

```haskell
class Functor f where
    fmap :: (a -> b) -> f a -> f b

instance Functor [] where
    fmap = map
```

实例应满足 `fmap id = id` 和 `fmap (g . h) = fmap g . fmap h`，分别对应保持恒等态射和保持复合。[Haskell 2010 语言报告，第 6.3.5 节](https://www.haskell.org/onlinereport/haskell2010/haskellch6.html)

#### 单子

范畴 $C$ 上的单子由自函子 $T:C\to C$ 和两个自然变换组成。单位 $\eta:\operatorname{Id}_C\Rightarrow T$ 在每个对象 $A$ 上给出态射 $A\to T(A)$，乘法 $\mu:T^2\Rightarrow T$ 把两层作用合并为一层。它们满足单位律和结合律：

$$
\mu\circ T\eta=\mu\circ\eta T=\operatorname{id}_T,
\qquad
\mu\circ T\mu=\mu\circ\mu T.
$$

在 Haskell 中，`pure :: a -> m a` 对应单位，`join :: m (m a) -> m a` 对应乘法。`Monad` 的类型签名规定了这些操作的形状，具体实例还应满足单子律。

#### 总结

我最初从“算子”的角度理解 Haskell。学到 `Functor` 后，列表给了我一个具体的例子：写出 `[a]` 可以描述元素的类型，使用 `fmap` 则能把对元素的操作提升为对整个列表的操作。

本文也有弊端，一方面本文试图从数学角度统一解释，但是文章叙述确实参杂各种工程术语，并且文章也叙述了很细小的工程细节，希望以后能够修改本文。

像haskell这一类语言简直是数学专业的神器，懊悔发现这门语言太晚！

[Parallel and Concurrent Programming in Haskell[Book]](https://www.oreilly.com/library/view/parallel-and-concurrent/9781449335939/)
