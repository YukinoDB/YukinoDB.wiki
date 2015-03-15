## Binary log

使用redo日志。按block组织记录；每个block计算crc32
日志写入一block后马上sync。

格式：

```
+--------+--------+------------+
| block  | record | key-size   | varint32
|        |        +------------+
|        |        |    key     | key-size
|        |        +------------+
|        |        | value-size | varint64
|        |        +------------+
|        |        |   value    | value-size
|        +--------+------------+
|                 ~    ...     ~
|        +--------+------------+
|        |        | block-size | 8 bytes
|        | tail   +------------+
|        |        |   crc32    | 4 bytes
+--------+--------+------------+

```
## Compaction策略

文件元数据：

* name: 文件系统上的文件名
* smallest-key: 文件包含的最小key
* laregest-key: 文件包含的最大key
* size: 文件的总大小
* ctime: 文件创建时间

sst文件名为：[last-version].sst
Level-0 文件：文件间的smallest-key和largest-key会相交。

0.sst
1.sst
...
n.sst

level-1 文件：level > 0 文件间的key都不会相交

10.sst
11.sst

level-0 compact to level-1:

```
l | +--------+             +-----------------+
e | | 0      |             | 2               |
v | +--------+             +-----------------+
e |     +-----------+            +-------------------------+
l |     | 1         |            | 3                       |
0 |     +-----------+            +-------------------------+
---------------------------------------------------------------
l |
e |                        +-------------------------------+
v |                        | 0                             |
e |                        +-------------------------------+
l |
1 |
---------------------------------------------------------------
```

策略：
最大level数：max-level

1. 当level-0文件数大于`max-num-level0-file`或者文件大小大于`max-size-level0-file`时候，compact最旧的文件到level-1；
2. 当level-N(0 < N < max-level - 1)文件总大小超过`max-size-level0-file * (N + 1)`时候，compact到下一(N + 1)level；
3. 当level-L(L = max-level - 1)文件总大小超过`max-size-level0-file * L`时候，compact本层所有文件；

最旧信息将最终被compact到最后一level。

## Version

Version表示每次Compaction发生后数据库状态（元数据）的快照

VersionPatch表示每次Compaction发生后的变化量。包含：
* last-version: 最后的列数据的sequence-number。
* next-file-number: 下一次sst文件的编号。
* deletion: 删除的文件。
* creation: 创建的文件。
* redo-log-number: 现在的redo日志文件编号。
* prev-redo-log-number: 前一个redo日志文件编号。
* compaction-level: compaction级别。
* compaction-key: compaction key。

Version + VersionPath = Current Version

Version的持久化：Version和VersionPatch需要持久化，为了方便Repair的实现。

* MANIFEST: 保存VersionPatch。
* CURRENT: 保存当前的MANIFEST文件名。

## Recovery

数据库重新被打开时，需要将数据恢复到一致的状态。

需要恢复的有两项：

* 元数据状态:
    * 当前所有level的文件列表与文件元数据。
    * last-version上一次的最后的版本号码。
    * redo-log/上一个redo-log的文件编号。
* key-value对。