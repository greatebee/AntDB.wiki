# postgresql 基于k8s的operator有状态部署
***
本文主要探讨AntDB基于docker的虚拟化分布式数据库应用。
通过本文实现下述功能：
* 如何制作AntDB镜像文件
* AntDB镜像支持sshd自启动功能
* 自定义容器网络
* 容器间路由互通的实现
* AntDB基于docker的虚拟化分布式数据库应用

***

# 版本说明
|postgres-operator 服务端版本|4.2.1|https://github.com/CrunchyData/postgres-operator/tree/v4.2.1|
|:-----|:-------|:-------|
|postgres-operator 客户端版本(pgo)|4.2.1|https://github.com/CrunchyData/postgres-operator/releases/download/v4.2.1/postgres-operator.4.2.1.tar.gz|
|kubernetes 版本|1.13+||
|docker 版本|18.09.8||
|go 版本|1.13.7|https://dl.google.com/go/go1.13.7.linux-amd64.tar.gz|
|expenv 版本|1.2.0|https://github.com/blang/expenv，expenv已在pgo客户端版本集成，但不用单独安装，直接安装pgo即可|
|postgresql 版本|11.6||
|容器内os 版本|centos7||

# postgres-operator 支持的Kuberentes storage类型

* HostPath
* NFS
* StorageOS
* Rook
* Google Compute Engine persistent volumes

and more.

# 需要准备的镜像
pgo-base 
and so on.

# 端口规划
##  容器端口
|容器|端口|配置文件路径|
|:-----|:-------|:----|
|API Server|8443|$HOME/.bashrc|
|nsqadmin|4151|$PGOROOT/deploy/deployment.json 和 $PGOROOT/deploy/service.json|
|nsqd|4150|$PGOROOT/deploy/deployment.json 和 $PGOROOT/deploy/service.json|

其中:
$PGOROOT指postgres-operator服务端版本解压后的根目录，如/data/pgo/odev/src/github.com/crunchydata/postgres-operator-4.2.1;
$HOME/.bashrc文件可从$PGOROOT/examples/envs.sh文件拷贝追加进去

## 服务端口
|服务|端口|配置文件路径|
|:-----|:-------|:----|
|postgresql|5432|$PGOROOT/conf/postgres-operator/pgo.yaml|
|pgbouncer|5432|$PGOROOT/conf/postgres-operator/pgo.yaml|
|pgbackrest|2022|$PGOROOT/conf/postgres-operator/pgo.yaml|
|postgres-exporter|9187|$PGOROOT/conf/postgres-operator/pgo.yaml|

## 应用端口
|应用|端口|配置文件路径|
|:-----|:-------|:----|
|pgbadger|10000|$PGOROOT/conf/postgres-operator/pgo.yaml|

# 安装部署
## 新建安装目录，并上传postgres-operator服务端版本
```
export GOPATH=/data/pgo/odev
mkdir -p $GOPATH/odev/src/github.com/crunchydata $GOPATH/odev/bin $GOPATH/odev/pkg
cd $GOPATH/odev/src/github.com/crunchydata
将下载的 postgres-operator-4.2.1.zip 版本上传至该路径，并解压。
解压后安装目录结构如下：

# pwd
/data/pgo/odev/src/github.com/crunchydata
# ll
total 36448
drwxr-x--- 35 root root     4096 Feb 19 09:46 postgres-operator-4.2.1
-rw-r-----  1 root root 37317064 Feb 18 10:42 postgres-operator-4.2.1.zip
# ll /data/pgo/odev/
total 16
drwxr-xr-x 5 root root 4096 Feb 18 10:41 bin
drwxr-x--- 2 root root 4096 Feb 11 12:01 pkg
drwxr-x--- 2 root root 4096 Feb 11 16:28 pv
drwxr-x--- 3 root root 4096 Feb 11 12:01 src
# ll postgres-operator-4.2.1
total 396
drwxr-x---  3 root root   4096 Jan 17 00:12 ansible
drwxr-x---  3 root root   4096 Jan 17 00:12 apis
drwxr-x--- 30 root root   4096 Jan 17 00:12 apiserver
-rw-r-----  1 root root   5510 Jan 17 00:12 apiserver.go
drwxr-x---  2 root root   4096 Jan 17 00:12 apiservermsgs
drwxr-x--- 12 root root   4096 Jan 17 00:12 bin
-rw-r-----  1 root root   5159 Jan 17 00:12 btn.png
drwxr-x---  2 root root   4096 Jan 17 00:12 centos7
drwxr-x---  5 root root   4096 Jan 17 00:12 conf
drwxr-x---  2 root root   4096 Jan 17 00:12 config
-rw-r-----  1 root root   9156 Jan 17 00:12 CONTRIBUTING.md
drwxr-x---  2 root root   4096 Jan 17 00:12 controller
-rw-r-----  1 root root 169205 Jan 17 00:12 crunchy_logo.png
drwxr-x---  2 root root   4096 Jan 17 00:12 deploy
drwxr-x---  2 root root   4096 Jan 17 00:12 events
drwxr-x---  8 root root   4096 Jan 17 00:12 examples
-rw-r-----  1 root root  20185 Jan 17 00:12 Gopkg.lock
-rw-r-----  1 root root    506 Jan 17 00:12 Gopkg.toml
drwxr-x---  6 root root   4096 Jan 17 00:12 hugo
drwxr-x---  4 root root   4096 Jan 17 00:12 installers
-rw-r-----  1 root root    801 Jan 17 00:12 ISSUE_TEMPLATE.md
drwxr-x---  2 root root   4096 Jan 17 00:12 kubeapi
-rw-r-----  1 root root  10784 Jan 17 00:12 LICENSE.md
drwxr-x---  6 root root   4096 Jan 17 00:12 licenses
drwxr-x---  2 root root   4096 Jan 17 00:12 logging
-rw-r-----  1 root root   4825 Jan 17 00:12 Makefile
drwxr-x---  2 root root   4096 Jan 17 00:12 ns
drwxr-x--- 10 root root   4096 Jan 17 00:12 operator
drwxr-x---  5 root root   4096 Jan 17 00:12 pgo
drwxr-x---  2 root root   4096 Jan 17 00:12 pgo-backrest
drwxr-x---  3 root root   4096 Jan 17 00:12 pgo-rmdata
drwxr-x---  3 root root   4096 Jan 17 00:12 pgo-scheduler
-rw-r-----  1 root root   6206 Jan 17 00:12 postgres-operator.go
-rw-r-----  1 root root    907 Jan 17 00:12 PULL_REQUEST_TEMPLATE.md
drwxr-x---  2 root root   4096 Jan 17 00:12 pv
-rw-r-----  1 root root  10698 Jan 17 00:12 README.md
drwxr-x---  4 root root   4096 Jan 17 00:12 redhat
drwxr-x---  2 root root   4096 Jan 17 00:12 rhel7
drwxr-x---  2 root root   4096 Jan 17 00:12 sshutil
drwxr-x---  4 root root   4096 Jan 17 00:12 testing
drwxr-x---  2 root root   4096 Jan 17 00:12 tlsutil
drwxr-x---  2 root root   4096 Jan 17 00:12 ubi7
drwxr-x---  2 root root   4096 Jan 17 00:12 util
drwxr-x---  8 root root   4096 Jan 17 00:12 vendor
 
```

## 配置环境变量 $HOME/.bashrc
1. $HOME/.bashrc文件可从$PGOROOT/examples/envs.sh文件拷贝追加进去(_**注意，是追加到原 $HOME/.bashrc 文件里**_)

2. envs.sh的环境变量说明

|环境变量|默认值|描述|
|:-----|:-------|:----|
|GOPATH|/data/pgo/odev|$PGOROOT/conf/postgres-operator/pgo.yaml|


# 总结
目前AntDB初步具备上云能力，且数据能持久存储。 但在HA高可用、主从架构方面，还不够完善，仍需继续探索。
# 参考
AntDB QQ群号：496464280

[AntDB github链接](https://github.com/ADBSQL)