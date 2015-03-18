## 数据类型

|类型|长度|说明|
|----|----|----|
|TINYINT|1 字节||
|SMALLINT|2 字节||
|INT|4 字节||
|BIGINT|8 字节||
|VARCHAR|变长|只支持UTF-8编码|
|BLOB|变长|二进制块|

## 存储结构

期望key排列为：

```
row-key-1:field-1
row-key-1:field-2
row-key-1:field-3
...
row-key-2:field-1
row-key-2:field-3
...
```

> 便于按行扫表

key-value pair:
[row-key + field-id] [value]

```
+----------+
|  row-key | 8 bytes
+----------+
| field-id | 2 bytes
+----------+

+-------------+
| indexed-key | 
+-------------+
|   field-id  | 2 bytes
+-------------+
```

## SQL

### DDL

* CREATE
* ALTER
* DROP

### DML

* INSERT
* UPDATE
* DELETE
* SELECT





