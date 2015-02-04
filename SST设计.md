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
| version    | 8 bytes (big-endian)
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
+--------+-------+-------+
| data   | block | chunk |
| region |       | chunk |
|        |       | ..... |
+--------+-------+-------+
| index  | block |  key  |
| region |       |  key  |
|        |       | ..... |
+--------+-------+-------+
| footer |       |       |
+--------+-------+-------+
```