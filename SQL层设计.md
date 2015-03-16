## 数据类型

|类型|名称|长度|说明|
|----|---|----|----|
|TINYINT|1|1|1|
|SMALLINT|1|1|1|
|INT|1|1|1|
|BIGINT|1|1|1|
|VARCHAR|1|1|1|
|BLOB|1|1|1|

## 存储结构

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

## SQL Parsing

select 1 + a from t

```asm
column_expr0:
add rax, 1
ret
```

```asm
call _next
mov rbx, 
call _to_int
```

