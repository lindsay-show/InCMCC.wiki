# Flume 部署说明文档

作者：xiaomeng  xiaomeng@chinamobile.com

小溪即时通信平台采用Apache Flume进行日志收集，并对收集的日志数据进行业务分析。当前使用的Flume为apache-flume-1.6.0稳定版，于2015年5月20日发布。本文主要说明flume-1.6.0版本的编译以及编译中可能遇到的问题的解决方案，flume导入Eclipse方式，以及当前Flume的编译部署流程。

## 一、官网Flume-1.6.0编译运行

### 1. 编译过程

- 1.从Flume官网下载界面 http://flume.apache.org/download.html 下载apache-flume-1.6.0源码

- 2.解压

- 3.进入apache-flume-1.6.0目录，执行 `mvn install -DskipTests` 编译

```sh
➜ ~ >tar -xzvf apache-flume-1.6.0-src.tar.gz
➜ ~ >cd apache-flume-1.6.0-src
#  -DskipTests 使编译跳过测试，不然会报错
➜ ~/apache-flume-1.6.0-src >mvn install -DskipTests
```

### 2. 编译问题总结

- ua_parser:ua-parser:jar:1.3.0下载失败

```sh
[ERROR] Failed to execute goal on project flume-ng-morphline-solr-sink: Could not resolve dependencies for project org.apache.flume.flume-ng-sinks:flume-ng-morphline-solr-sink:jar:1.6.0: Failed to collect dependencies at org.kitesdk:kite-morphlines-all:pom:1.0.0 -> org.kitesdk:kite-morphlines-useragent:jar:1.0.0 -> ua_parser:ua-parser:jar:1.3.0: Failed to read artifact descriptor for ua_parser:ua-parser:jar:1.3.0: Could not transfer artifact ua_parser:ua-parser:pom:1.3.0 from/to maven-twttr (http://maven.twttr.com): Connect to maven.twttr.com:80 [maven.twttr.com/199.59.149.208] failed: Operation timed out -> [Help 1]
```
- 解决方案

修改flume-ng-sinks目录下地pom.xml文件，将flume-ng-morphline-solr-sink模块注释，暂不编译

### 3. Flume启动

运行如下命令启动flume，-n 指定agent名称，其中openfire_agent为openfire-agent.conf配置文件中的agent名称，-c 指定conf目录，-f 指定配置文件。

```sh
./bin/flume-ng agent -n openfire_agent -c conf -f conf/openfire-agent.conf
```

Note: 必须用-c 指定conf目录，因为flume会在conf目录下查找log4j.properties，用于配置log4j，不然会提示错误

```sh
log4j:WARN No appenders could be found for logger
```

### 4. Flume启动成功判断

#### openfire agent端

- 判断启动了正确的配置

```sh
27 Aug 2015 13:47:59,539 INFO  [lifecycleSupervisor-1-0] (org.apache.flume.node.PollingPropertiesFileConfigurationProvider.start:61)  - Configuration provider starting
```
- 判断是否加载了正确的配置文件，这里为conf/openfire-agent.conf

```sh
27 Aug 2015 13:47:59,556 INFO  [conf-file-poller-0] (org.apache.flume.node.PollingPropertiesFileConfigurationProvider$FileWatcherRunnable.run:133)  - Reloading configuration file:/cmcc/datacenter/flume/conf/openfire-agent.conf
```

#### openfire collector端

- 判断启动了正确的配置

```sh
27 Aug 2015 13:48:08,019 INFO  [lifecycleSupervisor-1-0] (org.apache.flume.node.PollingPropertiesFileConfigurationProvider.start:61)  - Configuration provider starting
```

- 判断是否加载了正确的配置文件，这里为conf/openfire-collector.conf

```sh
27 Aug 2015 13:48:08,036 INFO  [conf-file-poller-0] (org.apache.flume.node.PollingPropertiesFileConfigurationProvider$FileWatcherRunnable.run:133)  - Reloading configuration file:/cmcc/datacenter/flume/conf/openfire-collector.conf
```

## 二、小溪平台Flume编译部署

### 1. 运行脚本自动编译部署流程

- 1).checkout datacenter仓库

```sh
➜ ~/Workspace/CC >svn checkout http://192.168.11.4/rhtx/rcs/code/trunk/datacenter
```

- 2).进入datacenter的flume/autodeploy目录，运行build脚本进行编译

```sh
➜ ~/Workspace/CC >cd datacenter/flume/autodeploy
➜ ~/Workspace/CC/datacenter/flume/autodeploy >./build.sh
```

- 3).编译完成后，在autodeploy目录下生成一个flume.tar文件，运行flumedeploy.sh脚本进行自动部署

```sh
➜ ~/Workspace/CC/datacenter/flume/autodeploy >./flumedeploy.sh -f FLUME_PATH -p AVRO_PORT -c COLLECTOR_IP -h "HOST1_IP HOST2_IP HOST3_IP" -d INSTALL_DIR
```

### 2. flume配置文件说明

针对小溪平台的flume配置文件在datacenter/flume/flume-conf目录下，主要分为openfire-agent.conf和openfire-collector.conf两个文件。

- openfire-agent.conf 文件配置的agent从openfire的日志文件中读取日志，并通过file channel传递至avro sink，avro端口为41415。

- openfire-collector.conf 文件配置的collector的source为avro，端口为41415，通过file channel传递至file sink，file Rolling时间暂设为10分钟

## 三、Flume开发

### 1. 将Flume导入Eclipse

- 进入flume源码目录，运行`mvn eclipse:eclipse -DdownloadSources -DdownloadJavadocs`，然后在Eclipse中导入已有工程即可

```sh
➜ ~/Workspace/CC/datacenter/flume >cd flume-src
➜ ~/Workspace/CC/datacenter/flume/flume-src >mvn eclipse:eclipse -DdownloadSources -DdownloadJavadocs
```

### 2. Flume注意事项

- 在openfire消息处理平台上，我们选取exec源，采用tail -F命令与exec源一起使用。在Flume代理关闭或重启时，派生出来的进程并不能保证100%关闭。这会导致出现永远不会退出的孤立的tail进程。tail -F是没有结束的，需要周期性地扫描父PID为1的tail -F进程表。如下所示：

```sh
[root@CMCC_13 tmp]# ps aux | grep tail | grep -v grep
root     18045  0.0  0.0 100944   720 ?        S    Aug26   0:08 tail -n +0 -F /cmcc/mrs/output/logs/of.log
root     23061  0.0  0.0 100940   612 ?        S    13:48   0:02 tail -n +0 -F /cmcc/mrs/output/logs/of.log
root     23124  0.0  0.0 101324   328 ?        S    Jan07   0:00 tail -n +0 -F /cmcc/openfire_src/autodeploy/output/openfire/logs/*.log
root     23319  0.0  0.0 101324   328 ?        S    Jan07   0:00 tail -n +0 -F /cmcc/openfire_src/autodeploy/output/openfire/logs/*.log
root     23387  0.0  0.0 100944   716 ?        S    Aug26   0:05 tail -n +0 -F /cmcc/mrs/output/logs/of.log
```

当前采用的措施如下：

1. 采用control.sh脚本进行Flume服务的开启与关闭

2. 在停止Flume服务时，通过ps命令查看仍然存在的tail -F path-to-log 的进程，并将其进行关闭，用于停止flume agent端的脚本函数如下:

```sh
stop1(){
    echo "     Shutting down flume agent..."
    ps -ef |grep 'org.apache.flume.node.Application' |grep -v grep|grep 'conf/openfire-agent.conf'|awk '{print $2}'|xargs kill -9
    ps aux |grep 'tail' |grep -v grep|grep 'logs/of.log'|awk '{print $2}'|xargs kill -9
}
```


### 3. Flume开发SVN版本控制说明

- 已忽视编译生成的target文件夹

- 已忽视与Eclipse工程相关的.classpath和.project以及.settings文件

#### SVN忽视设置说明

将svnignore和svnignore.sh放在同一目录下，配置BASE_DIR（即flume-src的存储目录），然后运行svnignore.sh脚本即可。

从 http://192.168.11.4/rhtx/rcs/code/trunk/datacenter checkout的版本已设置好忽视文件。一般情况下，不需要再运行svnignore.sh脚本。

Note：为了免误操作，请在理解脚本和svnignore的基础上修改脚本和svnignore文件，然后再进行svn ignore的设置

- svnignore文件内容

```sh
.classpath
.project
.settings
target
svnignore
```
- svnignore.sh文件内容

```sh
#!/bin/bash

BASE_DIR=~/Workspace/CC/datacenter/flume/flume-src
SVNIGNORE_DIR=`pwd`

FILE_IGNORE_DIR=(
.
flume-ng-auth
flume-ng-channels/flume-file-channel
flume-ng-channels/flume-jdbc-channel
flume-ng-channels/flume-kafka-channel
flume-ng-channels/flume-spillable-memory-channel
flume-ng-clients/flume-ng-log4jappender
flume-ng-configuration
flume-ng-core
flume-ng-embedded-agent
flume-ng-legacy-sources/flume-avro-source
flume-ng-legacy-sources/flume-thrift-source
flume-ng-node
flume-ng-sdk
flume-ng-sinks/flume-dataset-sink
flume-ng-sinks/flume-hdfs-sink
flume-ng-sinks/flume-hive-sink
flume-ng-sinks/flume-irc-sink
flume-ng-sinks/flume-ng-elasticsearch-sink
flume-ng-sinks/flume-ng-hbase-sink
flume-ng-sinks/flume-ng-kafka-sink
flume-ng-sinks/flume-ng-morphline-solr-sink
flume-ng-sources/flume-jms-source
flume-ng-sources/flume-kafka-source
flume-ng-sources/flume-scribe-source
flume-ng-sources/flume-twitter-source
flume-ng-tests
flume-tools
)

for IGNORE_DIR in ${FILE_IGNORE_DIR[@]}
do
    cd $BASE_DIR/$IGNORE_DIR
    echo `pwd`
    svn propset svn:ignore -F $SVNIGNORE_DIR/svnignore .
done
```

