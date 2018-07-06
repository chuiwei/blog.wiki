# 知识点：
redis是个key-value的内存型数据库，每个key-value对应一个dictEntry。
因为redis对顺序没有要求，所以key-value数据结构的底层实现采用了hashtable。
将key进行hash后得到索引值，按照索引值将key存入不同的bucket从而实现key的分组
使用链表来解决hash碰撞的问题，相同hash值的key放入链表后在放入bucket
当存储的数据很多时，hashtable退化为多个链表，通过rehash的方式对bucket扩容，从而提高效率

三个内存分配器：libc、jemalloc、tcmalloc，其中jemalloc是默认的内存分配器，对内存碎片的处理相对比较好，好在哪里？
jemalloc将内存划分为小、大、巨大三个范围，每个范围内有划分了多种大小的内存块，根据存储的数据大小合理从这些内存块中选取适当的内存块进行存储，从而最大限度的利用内存，减少内存碎片的出现。4KB以下为小、4MB以下为大，4MB以上为巨大
### 2.集合和有序集合的区别
集合无序，不可重复
有序集合有序，不可重复，有一个score字段，用来排序
### 3.SDS是什么东西？
简单动态字符串，redis基本的数据结构之一
### 4.bucket是啥东西？
hashtable的容器单位
### 5.rehash
即重新索引
首先，为ht[1]分配空间，分配的大小为比used大的第一个2^n
然后，通过两种途径逐步对ht[0]上的dictEntry::key，重新进行索引
> 索引值与ht[1]大小相关，所以会分散原来索引在一个bucket上的dictEntry
> 两种途径分别是：1)在增、改、查具体的key时，2)redis会定时逐步的对一部分key进行rehash

[【Redis基本数据结构】字典实现](https://segmentfault.com/a/1190000004850844)