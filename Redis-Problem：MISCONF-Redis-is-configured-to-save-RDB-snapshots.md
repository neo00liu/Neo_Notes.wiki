- 问题描述：MISCONF Redis is configured to save RDB snapshots, but is currently not able to persist on disk.

- 产生原因：数据持续写入，读取速度远低于写入速度。 默认情况下，如果在RDB snapshots持久化过程中出现问题，设置该参数后，Redis是不允许用户
进行任何更新操作(set...)。避免人为强制停止redis 快照。

- 解决方法：
```
root@ubuntu:/usr/local/redis/bin# ./redis-cli

127.0.0.1:6379> config set stop-writes-on-bgsave-error no

OK
```
这仅仅是让程序忽略了这个异常，使得程序能够继续往下运行，但实际上数据还是会存储到硬盘失败.