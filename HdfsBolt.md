## HDFSBOLT
    向hdfs写入数据
### 使用示例
```java
        SyncPolicy syncPolicy = new CountSyncPolicy(100); //每100条hdfs同步一次磁盘
        DailyRotationPolicy rotationPolicy = new DailyRotationPolicy(); //文件每天归档

        FileFolderByDateNameFormat fileNameFormat = new FileFolderByDateNameFormat()
                .withPath("/user/lcy/jdata"); //hdfs路径
        RecordFormat format = new DelimitedRecordFormat()
                .withFieldDelimiter(","); //不同field之间的分隔符

        UmeHdfsBolt hdfsbolt = new UmeHdfsBolt()
                .withFsUrl("hdfs://ip:8020") //hdfs url
                .withFileNameFormat(fileNameFormat)
                .withRecordFormat(format)
                .withRotationPolicy(rotationPolicy)
                .withSyncPolicy(syncPolicy);
```
### 示例说明
按照示例编码，输出到hdfs形式如下：

bolt接收到的每条数据为hdfs中的一行；

输出到hdfs路径为 设定的路径/日期/默认文件名；

hdfsbolt的每个线程会输出到一个文件，topology重启会产生新文件；

文件每天归档

### 其他功能
FileSizeRotationPolicy 支持按固定文件大小归档；TimedRotationPolicy支持按固定时间归档；

如有其他归档方式需求，可以实现FileRotationPolicy接口，参考DailyRotationPolicy源码。

通过实现FileNameFormat接口自定义文件路径及文件名，参考FileFolderByDateNameFormat

### FileFolderByDateNameFormat
FileFolderByDateNameFormat实现目前常用的存储路径。
使用示例
```java
       FileFolderByDateNameFormat fileNameFormat = new FileFolderByDateNameFormat()
                .withPath("/user/lcy/ticket/data/test").withName("all_data");
```
会自动在路径之后增加日期，文件名中也会增加日期。

最终使用的路径类似如下：

/user/lcy/ticket/data/test/2016-07-19/all_data.2016-07-19-10-0-1468916061637.txt


### end

