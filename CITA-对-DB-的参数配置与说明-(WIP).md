## RocksDB 简单介绍
当前 CITA 使用 RocksDB 作为其底层存储的数据库。

### Flush Memtable 的触发条件
在下面这几种条件下RocksDB会flush memtable到磁盘.

1. 当某一个memtable的大小超过write_buffer_size.
2. 当总的memtable的大小超过db_write_buffer_size.
3. 当WAL文件的大小超过max_total_wal_size之后 最后一个条件的原因是，当WAL文件大小太大之后，我们需要清理WAL,因此此时我们需要将此WAL对应的数据都刷新到磁盘，也是刷新Memtable.

## 参数配置及相关配置

### Columns
CITA 总共创建了 7 个 columns, 分别在 Executor 与 Chain 微服务中使用。它们分别是：
* COL_STATE
* COL_HEADERS
* COL_BODIES
* COL_EXTRA
* COL_TRACE
* COL_ACCOUNT_BLOOM
* COL_NODE_INFO

### 数据库配置
* columns : 7 (COLUMNS)
* cache_sizes : 2 M for each column
* max_open_files : 512
* compaction (default as ssd ): 
    * initial_file_size : 64 * 1024 * 1024
    * file_size_multiplier : 1
    * write_rate_limit : None

* wal : true

### 其它选项
* see rocksdb_options_create for default options
* max_total_wal_size : 64 * 1024 * 1024
* verify_checksums_in_compaction : 0
* create_if_missing : true
* use_fsync : false
* db_write_buffer_size : 4 * 64 * 1024 * 1024
* max_background_flushes : 2
* max_background_compactions : 2
* compaction_style : DBLevelCompaction
* target_file_size_base : 64 * 1024 * 1024
* target_file_size_multiplier : 1

### Column 选项
* compaction_style : DBLevelCompaction
* target_file_size_base : 64 * 1024 * 1024
* target_file_size_multiplier : 1
* db_write_buffer_size : 4 * 64 * 1024 * 1024
* block_opts.cache : 2 * 1024 * 1024

## 关键配置说明
在说明配置之前先简单介绍一下 RocksDB。
* max_total_wal_size

wal 的最大