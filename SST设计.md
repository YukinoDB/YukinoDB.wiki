
1. ## 名词解释

|*名词*|*说明*|
|------|-----|
|slice|一个key-value对组成的byte array|
|chunk|保存在文件中的slice|
|block|多个chunk组成，尽量凑成一页|

## Key-Value

为防止多次IO和内存拷贝，key-value都放置在一个byte array中。

```
+------------+
| len        | 5 bytes
+------------+
| key_len    | 4 bytes
+------------+
| key bytes  | 由key_len指定
~            ~
+------------+
| value bytes| 由len - key_len指定
~            ~
+------------+
```

由key-value对的设计可知，key-value有以下限制：
* 最大key长度: 4GB
* 最大value长度：1TB - 4GB = 1020GB
* 最大key-value总长度：1TB
* 最大版本数：18446744073709551616

2. ## SST文件结构

```
+--------+-------+-------+ <- 文件头
| data   | block | chunk |
| region |       | chunk |
|        |       | ..... |
+--------+-------+-------+
| index  | block |  key  |
| region |       |  key  |
|        |       | ..... |
+--------+-------+-------+
| footer |       |       |
+--------+-------+-------+ <- 文件尾
```

2.1 ### footer

footer是sst的元数据保存区域，位置处于文件的最尾部。

```
footer

+----------------+
| file-version   | varint32-encoding
+----------------+
| restart-count  | varint32-enoding
+----------------|
| block-size     | varint32-encoding
+----------------+
| padding bytes  |
+----------------+
| index-offset   | varint64-encoding
+----------------+
| magic-number   | 4 bytes
+----------------+
```

它包含以下部分：

* file-version: 文件版本号
* index-offset: 索引区域的偏移量，相对于文件尾部。
* footer-len: footer区域的总长度。
* magic-number: 幻数，用来确定文件类型。
* restart-count: 前缀压缩的恢复计数，前缀压缩算法达到此数量后就重置，重新开始计算前缀。
* padding bytes: 填充字节，将footer填充为固定长度。
* block-size: 块大小。

### 2.2 block

block是sst最小的IO单位，即每次读写都只会读写1 block大小的数据。

block-size应该要设置为一页大小。

结构：

```
block:
+-----------+
| chunk0    |
+-----------+
| chunk1    |
+-----------+
| .....     |
+-----------+
| chunkN    |
+-----------+
| index     | 4 bytes * (num_index)
+-----------+
| num_index | 4 bytes
+-----------+ 
| trailer   |
+-----------+

chunk:
+-------------------+
| shared_size       | varint32-encoding
+-------------------+
| unshared_size     | varint32-encoding
+-------------------+
| value_size        | varint64-encoding
+-------------------+
| unshared_key_data | unshared_size
+-------------------+
| value_data        | value_size
+-------------------+

trailer
+-------+
| type  | 1 byte
+-------+
| crc32 | 4 bytes
+-------+
```

*前缀压缩保存*

```
如果有key：

1 aaa
2 aaab
3 aaabcc
4 aab
5 aabc

前缀压缩结果：
  -----------------
1 | 0 | a | a | a |
  -----------------
2 | 3 | b |
  -----------------
3 | 4 | c | c |
  -----------------
4 | 0 | a | a | b
  -----------------
5 | 3 | c |
  -----------------
```



