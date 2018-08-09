MySQL 5.7组复制英文原文：https://dev.mysql.com/doc/refman/5.7/en/group-replication.html

本章介绍MySQL Group Replication(MySQL组复制)技术，以及如何安装、配置和监控复制组。MySQL组复制通过MySQL插件实现弹性的、高可用的、可容错的复制拓扑结构。

MySQL复制组可以在单主模式(single-primary/single-master)下自动选举出一个主节点，从而只允许在同一时刻只有该主节点可以更新数据。另外，对于MySQL的高级使用人员，可以通过复制组实现多主模型(multi-primary)，这种模型下，所有的主节点都可以在同一时刻接受更新操作，即并发写。

MySQL有一个内置的组成员服务(group membership service)，该服务动态地维护了组中成员以及可用成员的信息视图。每当成员离开组、加入组时，该视图都会随之更新。如果某MySQL实例在非预期的情况下离开了组，失败探测机制可以探测出这种情况并通知组，告知视图已经更改，这是自动完成的。
