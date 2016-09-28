## 素数算法的一些优化
[TOC]

在此次作业中，主要通过eratosthenes筛法实现题目要求，核心算法是eratosthenes素数筛法，但是在此基础上又有所改进，eratosthenes筛法的思想和细节都已经非常清楚了，所以报告的主要汇报我对筛法的一些优化。
### 优化点1
筛的范围由$N$降为$\sqrt N $.
 因数都是成对出现的。比如，100的因数有：1和100，2和50，4和25，5和20，10和10。看出来没有？成对的因数，其中一个必然小于等于100的开平方，另一个大于等于100的开平方。
```c
 void eratosthenes_sieve(LLI n)
{
    int totPrimes = 0;
    memset(flag, false, sizeof(flag));
    int sqrtn = sqrt(n + 0.5);
    for (int i = 2; i <= sqrtn; i++) {
        if (!flag[i]) {
            primes[totPrimes++] = i;
            for (int j = i * i; j <= n; j += i) {
                flag[j] = true;
            }
        }
    }
    for (int i = sqrtn + 1; i <= n; i++) {
        if (!flag[i])
            primes[totPrimes++] = i;
    }
}
```
 算法复杂度为$O(n*logn*logn)$
 证明：[http://www.wikiwand.com/en/Sieve_of_Eratosthenes#/Algorithmic%20complexity](http://www.wikiwand.com/en/Sieve_of_Eratosthenes#/Algorithmic%20complexity)
 
### 优化点2
回顾Eratosthenes筛法，它可能对同一个质数筛去多次。那么如果用某种方法使得每个合数只被筛去一次就变成是线性的了。也就是所谓的欧拉筛法。
```c
void euler_sieve(LLI n)
{
    int totPrimes = 0;
    memset(flag, false, sizeof(flag));
    for (int i = 2; i <= n; i++) {
        if (!flag[i])
            primes[totPrimes++] = i;
        for (int j = 0; i * primes[j] <= n; j++) {
            flag[i*primes[j]] = true;
            if (i % primes[j] == 0)
                break;
        }
    }
}
```
时间复杂度由原本的$O(n*logn*logn)$降为$O(n)$
#### 证明
证明分两部分。首先证每个合数都会被筛到（正确性），其次证每个合数只会被筛到一次（复杂度）。

假设对于合数$n=p_1^{k_1}...p_m^{k_m}$, 这里的$i$就是外层循环里枚举的$i$,而$p_1...p_m$就是内层枚举的质数.
1、所有合数都会被筛去(算法的正确性)：$n$一定会在$i$枚举到$p_1^{k_1-1}p_2^{k_2}...p_m^{k_m}$时被筛去(此时$p_i$一定已经筛出来了，因为它是小于等于$i$的)

2、所有合数都只会被它最小的质因数筛去(算法的复杂度)：若当前有一个质数$p_x(x>1)$也筛去了$n$，那么此时的$i=p_1^{k_1}...p_x^{k_x-1}...p_m^{k_m}$。

### 优化点3
考虑存储素数的容器：构造定长的布尔型容器，而非直接构造一个整性的容器。
理由如下：
首先整型的容器，浪费内存空间。比方说，使用32位的C/C++或者是Java，那么每个 int 都至少用掉4个字节的内存。当 N 很大时，内存开销就成问题了。
其次，当 N 很大时，频繁地对一个大的容器进行删除操作可能会导致频繁的内存分配和释放（具体取决于容器的实现方式）；而频繁的内存分配/释放，会导致明显的CPU占用并可能造成内存碎片。

使用布尔型容器的好处在于：
其一，由于容器是定长的，运算过程中避免了频繁的内存分配/释放；其二，在某些语言中，布尔型占用的空间比整型要小。比如C++的 bool 仅用1字节。

### 确定质数的分布范围
作业题目中，给出的$N$表示需要打印的素数的个数，所以有一个问题：这$N$个素数会分布在多大的范围内？
借助于[素数定理](https://zh.wikipedia.org/wiki/%E8%B3%AA%E6%95%B8%E5%AE%9A%E7%90%86)，素数定理是说素数的分布式有规律的，用公式来描述就是 $x \over ln(x)$，所以可以得出以下结论:
> 第$N$个素数$p(N)$的渐进估计为$p(N)=N*ln(N)$
这样就回答了一开始的问题: $N$个素数分布在多大的范围内。

### 大整数类
我实现了大整数的基本数学运算操作：加，减，乘，除以及比较操作：大于，小于，等于，大于等于，小于等于。
#### 问题
上面提到在确定素数的范围时需要用到对数操作，截至目前，我还没有理清楚如何实现大整数的对数运算，接下来的时间里我会查阅更多资料实现这个操作。
鉴于少一个大整数的对数运算操作，所以这次作业我没有用自己实现的大整数类，后续实现对数运算之后，将会补上。
### 总结
通过查阅资料以及认真思考，从以上三个点着手对经典的eratosthenes进行改进。不足之处在于没有做改进前和改进后的实验对比，仅仅是在理论上分析改进前后的差异。
### 参考
[1][http://debug18.com/introduction-to-sieve-method/](http://debug18.com/introduction-to-sieve-method/)
[2][https://zh.wikipedia.org/wiki/%E8%B3%AA%E6%95%B8%E5%AE%9A%E7%90%86](https://zh.wikipedia.org/wiki/%E8%B3%AA%E6%95%B8%E5%AE%9A%E7%90%86)
[3][http://www.wikiwand.com/en/Sieve_of_Eratosthenes/](http://www.wikiwand.com/en/Sieve_of_Eratosthenes/)