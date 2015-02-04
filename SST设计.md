# SST设计

## 名词解释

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

## SST文件结构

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

### footer

footer是sst的元数据保存区域，位置处于文件的最尾部。

它包含以下部分：

* file-version: 文件版本号
* index-offset: 索引区域的偏移量，相对于文件尾部。
* footer-len: footer区域的总长度。
* magic-number: 幻数，用来确定文件类型。


```
footer

+----------------+
| file-version   | varint32-encoding
+----------------+
| min-key-offset | 
+----------------+
| max-key-offset | 
+----------------+
| index-offset   | varint64-encoding
+----------------+
| footer-len     | 2 bytes
+----------------+
| magic-number   | 4 bytes
+----------------+
```