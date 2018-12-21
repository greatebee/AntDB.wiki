AntDB在写频繁的场景中，会产生大量的WAL日志，如果有索引的情况下，WAL日志量会远超实际更新的数据量。 

造成这种情况的原因有2点： 

1. 在checkpoint之后第一次修改页面，需要在WAL中输出整个page，即全页写FPI(full page writes)，默认8KB。
2. 更新记录时如果新记录位置(ctid)发生变更，索引记录也要相应变更。
更严重的是索引记录的变更又有可能导致索引页的全页写，进一步加剧了WAL写放大。 
而pg的更新过程，是将记录标记为无效后，插入一条新记录。当fillfactor=100%的情况下，就会产生FPI。


WAL的优化

1. 增加HOT_UPDATE比例fillfactor

普通的UPDATE经常需要更新2个数据块，并且可能还要更新索引page，这些又都有可能产生FPI。
而HOT_UPDATE只修改1个数据块，需要写的WAL量也大大减少。 

2. 压缩wal_compression

PostgreSQL9.5新增加了一个wal_compression参数，设为on可以对FPI进行压缩，削减WAL的大小。

本文主要探讨AntDB4.0在批量INSERT/UPDATE场景下，上述两个参数在WAL日志压缩和SQL执行性能之间的测试情况整理。

## 批量INSERT对比测试


![](https://github.com/greatebee/AntDB/blob/master/1.png)
off 100% 指 wal_compression=off，fillfactor=100. 以此类推。

wo shi sm