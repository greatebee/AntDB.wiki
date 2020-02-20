# postgresql 基于k8s的operator有状态部署
***
本文主要探讨postgresql基于k8s通过operator实现有状态部署的实施方案。
通过本文实现下述功能：
* operator 部署
* postgresql 部署
* 访问 postgresql 服务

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
**operator相关镜像：**

$PGOROOT/bin/pull-from-gcr.sh，修改下述2个配置后，执行该脚本自动拉取镜像
1. 修改脚本的仓库地址，将原'us.gcr.io/container-suite'修改为'crunchydata'
2. 修改镜像的版本号 $PGO_IMAGE_TAG，最新的是 centos7-4.3.0 ，此处我们调整为 centos7-4.2.1

镜像文件较大，需耐心等待 1 小时左右，包括下列镜像

* pgo-event
* pgo-backrest-repo
* pgo-backrest-restore
* pgo-scheduler
* pgo-sqlrunner
* postgres-operator
* pgo-apiserver
* pgo-rmdata
* pgo-backrest
* pgo-load
* pgo-client

**postgresql相关镜像：**

$PGOROOT/bin/pull-ccp-from-gcr.sh，修改下述2个配置后，执行该脚本自动拉取镜像

1. 修改脚本的仓库地址，将原'us.gcr.io/container-suite'修改为'crunchydata'
2. 修改镜像的版本号 $CCP_IMAGE_TAG，最新的是 centos7-12.1-4.3.0 ，此处我们调整为 centos7-11.6-4.2.1

镜像文件较大，需耐心等待 1 小时左右，包括下列镜像
* crunchy-postgres
* crunchy-backup
* crunchy-collect
* crunchy-pgbadger
* crunchy-pgbouncer
* crunchy-pgbasebackup-restore
* crunchy-pgdump
* crunchy-pgrestore

**另外，需单独手工拉取一个 postgres-ha 的高可用镜像，命令如下：**
```
docker pull crunchydata/crunchy-postgres-ha:centos7-11.6-4.2.1
```

**其他工具类相关镜像：**

执行脚本 $PGOROOT/bin/pre-pull-crunchy-containers.sh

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
## 1. 新建安装目录，并上传postgres-operator服务端版本
```
--k8s集群所有主机都需要创建目录
export GOPATH=/data/pgo/odev
mkdir -p $GOPATH/odev/src/github.com/crunchydata $GOPATH/odev/bin $GOPATH/odev/pkg $GOPATH/odev/pv

--以下步骤只在某台机器执行即可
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

## 2. 配置环境变量 $HOME/.bashrc
1. $HOME/.bashrc文件可从$PGOROOT/examples/envs.sh文件拷贝追加进去

(_**注意，是追加到原 $HOME/.bashrc 文件里**_)

2. envs.sh的环境变量说明

|环境变量|默认值|描述|
|:-----|:-------|:----|
|GOPATH|/data/pgo/odev|$PGOROOT/conf/postgres-operator/pgo.yaml|

参考官方链接 https://access.crunchydata.com/documentation/postgres-operator/4.2.1/installation/common-env/

## 3. 调整配置
1. $PGOROOT/conf/postgres-operator/pgo.yaml

```
CCPImageTag:  centos7-11.6-4.2.1
PrimaryStorage: hostpathstorage
BackupStorage: hostpathstorage
ReplicaStorage: hostpathstorage
BackrestStorage: hostpathstorage
PGOImageTag:  centos7-4.2.1
```

其他默认即可

2. vim $PGOROOT/pv/create-pv.sh

```
for i in {1..10}
```

默认创建100个pv，测试时调整为10个即可

3. vim $PGOROOT/pv/crunchy-pv.json

```
"hostPath": {
        "path": "/data/pgo/odev/pv/"
    }
```

并将该目录修改为 777 权限，否则后续pod使用该pv时会报权限不足

chmod 777 /data/pgo/odev/pv/

** 注 若使用hostPath 存储类型，则k8s集群中所有主机都必须创建该目录，且赋予777权限，否则也会报权限不足的错误。 **


## 4. 创建k8s 的namespace

```
make setupnamespaces
```

输出打印信息

```
cd deploy && ./setupnamespaces.sh
creating pgo namespace to deploy the Operator into...
namespace pgo created

creating namespaces for the Operator to watch and create PG clusters into...
namespace pgouser1 creating...
Error from server (NotFound): namespaces "pgouser1" not found
error: 'pgo-created-by' already has a value (add-script), and --overwrite is false
error: 'vendor' already has a value (crunchydata), and --overwrite is false
error: 'pgo-installation-name' already has a value (devtest), and --overwrite is false
namespace pgouser2 creating...
Error from server (NotFound): namespaces "pgouser2" not found
error: 'pgo-created-by' already has a value (add-script), and --overwrite is false
error: 'vendor' already has a value (crunchydata), and --overwrite is false
error: 'pgo-installation-name' already has a value (devtest), and --overwrite is false
```

确认创建namespace成功。若成功，会创建3个namespace，其中

pgo 用于operator

pgouser1/2 用于operator监控在这2个namespace的pod运行状态

namespace的名称均在 $HOME/.bashrc 中配置

```
# kubectl get ns |grep pgo
pgo                    Active   99s
pgouser1               Active   97s
pgouser2               Active   49s
```

## 5. 创建PV，即operator使用到的Storage

```
$PGOROOT/pv/create-pv.sh
```

输出的打印信息
```
create the test PV and PVC using the HostPath dir
creating PV crunchy-pv1
warning: deleting cluster-scoped resources, not scoped to the provided namespace
Error from server (NotFound): persistentvolumes "crunchy-pv1" not found
persistentvolume/crunchy-pv1 created
creating PV crunchy-pv2
warning: deleting cluster-scoped resources, not scoped to the provided namespace
Error from server (NotFound): persistentvolumes "crunchy-pv2" not found
persistentvolume/crunchy-pv2 created
```

确认pv创建成功
```
# kubectl get pv |grep crunchy-pv
crunchy-pv1                                1Gi        RWX            Retain           Available                                                   2m55s
crunchy-pv2                               1Gi        RWX            Retain           Available                                                   2m39s
crunchy-pv3                               1Gi        RWX            Retain           Available                                                   2m12s
crunchy-pv4                               1Gi        RWX            Retain           Available                                                   2m11s
crunchy-pv5                               1Gi        RWX            Retain           Available                                                   2m9s
crunchy-pv6                               1Gi        RWX            Retain           Available                                                   2m7s
crunchy-pv7                               1Gi        RWX            Retain           Available                                                   2m31s
crunchy-pv8                               1Gi        RWX            Retain           Available                                                   2m
crunchy-pv9                               1Gi        RWX            Retain           Available                                                   2m2s
crunchy-pv10                               1Gi        RWX            Retain           Available                                                   116s
```

## 6. 配置pgouser

该脚本默认安装一个pgouser，用户账号为 pgoadmin， 用户密码为 examplepassword， 用户角色为 pgoadmin。
```
$PGOROOT/deploy/install-bootstrap-creds.sh
```

并新建 $HOME/.pgouser 文件，将上述用户信息写入该隐藏文件

```
vim $HOME/.pgouser

pgoadmin:examplepassword
```

## 7. 配置RBAC (Role Based Access Controls) ，即用户认证

```
make installrbac
```

输出的打印信息

```
cd deploy && ./install-rbac.sh
clusterrole.rbac.authorization.k8s.io "pgo-cluster-role" deleted
./install-rbac.sh: line 20: oc: command not found
secret "pgorole-pgoadmin" deleted
secret/pgorole-pgoadmin created
secret "pgouser-pgoadmin" deleted
secret/pgouser-pgoadmin created
clusterrole.rbac.authorization.k8s.io/pgo-cluster-role created
serviceaccount/postgres-operator created
clusterrolebinding.rbac.authorization.k8s.io/pgo-cluster-role created
role.rbac.authorization.k8s.io/pgo-role created
rolebinding.rbac.authorization.k8s.io/pgo-role created
Generating a 2048 bit RSA private key
......................................+++
..........................+++
writing new private key to '/data/pgo/odev/src/github.com/crunchydata/postgres-operator-4.2.1/conf/postgres-operator/server.key'
-----
Generating public/private rsa key pair.
Your identification has been saved in /data/pgo/odev/src/github.com/crunchydata/postgres-operator-4.2.1/conf/pgo-backrest-repo/ssh_host_rsa_key.
Your public key has been saved in /data/pgo/odev/src/github.com/crunchydata/postgres-operator-4.2.1/conf/pgo-backrest-repo/ssh_host_rsa_key.pub.
The key fingerprint is:
SHA256:xYwtJcKo10N/afIEHfwNq3Vqj4/6fzCeN3mdM41l0xw root@host-10-1-241-159
The key's randomart image is:
+---[RSA 2048]----+
|     o. .oo.     |
|    . o..Bo .    |
|   . o .o.=o +   |
|  . . o oo= + oE |
|   .   .S* o o .o|
|          o o o.=|
|           . + B*|
|            ..=**|
|          .ooooo=|
+----[SHA256]-----+
```

## 8. 部署postgresql-operator

上述准备工作准备完毕后，开始部署 postgresql-operator

```
make deployoperator
```

输出的打印信息

```
cd deploy && ./deploy.sh
secret/pgo-backrest-repo-config created
secret/pgo.tls created
configmap/pgo-config created
deployment.apps/postgres-operator created
service/postgres-operator created
```

确认 postgres-operator部署成功

```
# kubectl get service postgres-operator -n pgo
NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
postgres-operator   ClusterIP   10.254.219.88   <none>        8443/TCP,4171/TCP,4150/TCP   34s
```

若确认部署成功，需在$HOME/.bashrc  文件新增一个环境变量

```
vim $HOME/.bashrc

export PGO_APISERVER_URL=https://10.254.219.88:8443
``` 

该变量的ip地址 即 返回的CLUSTER-IP 地址，端口 8443。

## 9. 验证部署是否成功

```
# kubectl get pod --selector=name=postgres-operator -n pgo
NAME                                 READY   STATUS    RESTARTS   AGE
postgres-operator-76c8564bf7-24m6j   4/4     Running   0          4m50s
```

查看pod的详细信息
```
# kubectl -n pgo describe pod postgres-operator-76c8564bf7-24m6j
Name:           postgres-operator-76c8564bf7-24m6j
Namespace:      pgo
Node:           10.1.241.159/10.1.241.159
Start Time:     Wed, 19 Feb 2020 16:15:11 +0800
Labels:         name=postgres-operator
                pod-template-hash=76c8564bf7
                vendor=crunchydata
Annotations:    <none>
Status:         Running
IP:             172.30.17.6
Controlled By:  ReplicaSet/postgres-operator-76c8564bf7
Containers:
  apiserver:
    Container ID:   docker://e39eebe1e125399f27390902e2bf55ec220e323e63943d69bf31b84d5a158b07
    Image:          crunchydata/pgo-apiserver:centos7-4.2.1
    Image ID:       docker-pullable://crunchydata/pgo-apiserver@sha256:f4452357b017bfcc1d5cd46bc41fb788676fd99f789fdc69df2d2744e6844ad6
    Port:           8443/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Wed, 19 Feb 2020 16:15:18 +0800
    Ready:          True
    Restart Count:  0
    Liveness:       http-get https://:8443/healthz delay=15s timeout=1s period=5s #success=1 #failure=3
    Readiness:      http-get https://:8443/healthz delay=15s timeout=1s period=5s #success=1 #failure=3
    Environment:
      CRUNCHY_DEBUG:           true
      PORT:                    8443
      PGO_INSTALLATION_NAME:   devtest
      PGO_OPERATOR_NAMESPACE:  pgo (v1:metadata.namespace)
      TLS_CA_TRUST:            
      TLS_NO_VERIFY:           false
      DISABLE_TLS:             false
      NOAUTH_ROUTES:           
      ADD_OS_TRUSTSTORE:       false
      DISABLE_EVENTING:        false
      EVENT_ADDR:              localhost:4150
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from postgres-operator-token-nwgjq (ro)
  operator:
    Container ID:   docker://2ac3dc308451e037249a2814a1bfc59a7f86a6722fa4266833281a68ed483050
    Image:          crunchydata/postgres-operator:centos7-4.2.1
    Image ID:       docker-pullable://crunchydata/postgres-operator@sha256:130ae1c27fdbe521de5b13bc97aeb2b7b9357dfb8a6ce53ed9fd838b238f028b
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Wed, 19 Feb 2020 16:15:21 +0800
    Ready:          True
    Restart Count:  0
    Readiness:      exec [ls /tmp] delay=4s timeout=1s period=5s #success=1 #failure=3
    Environment:
      CRUNCHY_DEBUG:           true
      NAMESPACE:               pgouser1,pgouser2
      PGO_INSTALLATION_NAME:   devtest
      PGO_OPERATOR_NAMESPACE:  pgo (v1:metadata.namespace)
      MY_POD_NAME:             postgres-operator-76c8564bf7-24m6j (v1:metadata.name)
      DISABLE_EVENTING:        false
      EVENT_ADDR:              localhost:4150
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from postgres-operator-token-nwgjq (ro)
  scheduler:
    Container ID:   docker://01c2503ab028b1c51d024885a523d2583800f9b704114e66d5652400496e1d01
    Image:          crunchydata/pgo-scheduler:centos7-4.2.1
    Image ID:       docker-pullable://crunchydata/pgo-scheduler@sha256:30abab23b091e080c88b6d8a81a84bbfd096e4078c524d44f5cea85e5f70d4f1
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Wed, 19 Feb 2020 16:15:24 +0800
    Ready:          True
    Restart Count:  0
    Liveness:       exec [bash -c test -n "$(find /tmp/scheduler.hb -newermt '61 sec ago')"] delay=60s timeout=1s period=60s #success=1 #failure=2
    Environment:
      CRUNCHY_DEBUG:           true
      PGO_OPERATOR_NAMESPACE:  pgo (v1:metadata.namespace)
      PGO_INSTALLATION_NAME:   devtest
      TIMEOUT:                 3600
      EVENT_ADDR:              localhost:4150
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from postgres-operator-token-nwgjq (ro)
  event:
    Container ID:   docker://9fed0866e06013874906e854d6c9226a9bea401ef98add9032add52b982755b5
    Image:          crunchydata/pgo-event:centos7-4.2.1
    Image ID:       docker-pullable://crunchydata/pgo-event@sha256:e904b1b2fb6b1434a70e53677dc549404b86a590ceec1eab6bbfc290b806a29c
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Wed, 19 Feb 2020 16:15:28 +0800
    Ready:          True
    Restart Count:  0
    Liveness:       http-get http://:4151/ping delay=15s timeout=1s period=5s #success=1 #failure=3
    Environment:
      TIMEOUT:  3600
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from postgres-operator-token-nwgjq (ro)
Conditions:
  Type              Status
  Initialized       True 
  Ready             True 
  ContainersReady   True 
  PodScheduled      True 
Volumes:
  postgres-operator-token-nwgjq:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  postgres-operator-token-nwgjq
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute for 300s
                 node.kubernetes.io/unreachable:NoExecute for 300s
Events:
  Type    Reason     Age    From                   Message
  ----    ------     ----   ----                   -------
  Normal  Scheduled  5m53s  default-scheduler      Successfully assigned pgo/postgres-operator-76c8564bf7-24m6j to 10.1.241.159
  Normal  Pulled     5m44s  kubelet, 10.1.241.159  Container image "crunchydata/pgo-apiserver:centos7-4.2.1" already present on machine
  Normal  Created    5m43s  kubelet, 10.1.241.159  Created container apiserver
  Normal  Started    5m41s  kubelet, 10.1.241.159  Started container apiserver
  Normal  Pulled     5m41s  kubelet, 10.1.241.159  Container image "crunchydata/postgres-operator:centos7-4.2.1" already present on machine
  Normal  Created    5m39s  kubelet, 10.1.241.159  Created container operator
  Normal  Pulled     5m38s  kubelet, 10.1.241.159  Container image "crunchydata/pgo-scheduler:centos7-4.2.1" already present on machine
  Normal  Started    5m38s  kubelet, 10.1.241.159  Started container operator
  Normal  Created    5m36s  kubelet, 10.1.241.159  Created container scheduler
  Normal  Started    5m35s  kubelet, 10.1.241.159  Started container scheduler
  Normal  Pulled     5m35s  kubelet, 10.1.241.159  Container image "crunchydata/pgo-event:centos7-4.2.1" already present on machine
  Normal  Created    5m33s  kubelet, 10.1.241.159  Created container event
  Normal  Started    5m31s  kubelet, 10.1.241.159  Started container event
```

查看pod使用到的镜像文件
```
# kubectl -n pgo describe pod postgres-operator-76c8564bf7-24m6j|grep Image:
    Image:          crunchydata/pgo-apiserver:centos7-4.2.1
    Image:          crunchydata/postgres-operator:centos7-4.2.1
    Image:          crunchydata/pgo-scheduler:centos7-4.2.1
    Image:          crunchydata/pgo-event:centos7-4.2.1
```

# 安装配置pgo客户端

## 1. 安装pgo客户端
```
cd $GOPATH/bin
上传客户端软件至该目录，直接解压即可
tar -zxvf postgres-operator.4.2.1.tar.gz
```

解压后目录内容
```
# ll
total 122132
drwxr-xr-x 5 root root     4096 Jan 17 00:47 conf
drwxr-xr-x 2 root root     4096 Jan 17 00:47 deploy
drwxr-xr-x 8 root root     4096 Jan 17 00:47 examples
-rwxr-xr-x 1 root root  2372066 Jan 17 00:47 expenv
-rwxr-xr-x 1 root root  2222592 Jan 17 00:47 expenv.exe
-rwxr-xr-x 1 root root  2366392 Jan 17 00:47 expenv-mac
-rwxr-x--- 1 root root 15075342 Feb 12 09:55 go
-rwxr-x--- 1 root root  3548071 Feb 12 09:55 gofmt
-rwxr-xr-x 1 root root 34510656 Jan 17 00:47 pgo
-rw-r--r-- 1 root root    53060 Jan 17 00:47 pgo-bash-completion
-rwxr-xr-x 1 root root 30746624 Jan 17 00:47 pgo.exe
-rwxr-xr-x 1 root root 34132472 Jan 17 00:47 pgo-mac
-rw-r--r-- 1 root root 44107304 Feb 17 17:16 postgres-operator.4.2.1.tar.gz
```

验证pgo客户端安装成功

```
# pgo version
pgo client version 4.2.1
pgo-apiserver version 4.2.1
```

## 2. 配置pgo客户端

新建pgouser

```
pgo create pgouser someuser --pgouser-namespaces="pgouser1,pgouser2" --pgouser-password=somepassword --pgouser-roles="pgoadmin"
```

验证创建pgouser是否成功

```
# pgo show pgouser someuser -n pgouser1

pgouser : someuser
roles : [pgoadmin]
namespaces : [pgouser1,pgouser2]
```

若创建pgouser成功，则编辑 $HOME/.pgouser 文件，将上述新建的用户 someuser 作为第一行加入

```
vim $HOME/.bashrc

someuser:somepassword
```

** 详细参考该链接 https://access.crunchydata.com/documentation/postgres-operator/4.2.1/security/configure-postgres-operator-rbac/ **

## 3. 创建postgresql 应用

```
# pgo create cluster mycluster  --ccp-image=crunchy-postgres-ha --ccp-image-tag=centos7-11.6-4.2.1 --namespace=pgouser1
created Pgcluster mycluster
workflow id a4432e24-0b73-4c53-b1c0-628ef8fda336
```

验证 postgresql 应用部署是否成功
```
# kubectl get pod -n pgouser1
NAME                                              READY   STATUS      RESTARTS   AGE
backrest-backup-mycluster-dp2g6                   0/1     Completed   0          36m
mycluster-9b6b9799b-tqq8p                         1/1     Running     0          36m
mycluster-backrest-shared-repo-6846ffbc4c-bjvw5   1/1     Running     0          36m
mycluster-stanza-create-wfc59                     0/1     Completed   0          36m
```
一共4个pod，其中

mycluster-9b6b9799b-tqq8p 该pod即postgresql服务，数据库实例由此pod提供；

其他3个pod为辅助类，提供数据库备份等服务。

## 4. 问题排查过程中，使用到的命令
```
# kubectl get pod -n pgouser1
# kubectl -n pgouser1 describe pod mycluster-stanza-create-m4fq7
# pgo status -n pgouser1
# docker logs f493df861e86
# docker inspect  f493df861e86
# pgo show cluster mycluster -n pgouser1
# kubectl --help
# pgo --help
```

# 访问postgresql服务
## 获取postgrsql 的服务信息

```
# kubectl -n pgouser1 describe pod mycluster-9b6b9799b-tqq8p|grep conn_url
{"conn_url":"postgres://172.30.17.10:5432/postgres","api_url":"http://172.30.17.10:8009/patroni","state":"running","role":"master","versio...
```
从返回的信息，可以获取服务地址为 172.30.17.10:5432/postgres

由于该镜像默认将ip使用md5访问，且数据库的初始用户密码未提供。因此 需要通过docker exec 方式进入容器后，通过localhost方式登录后，修改密码后，方能连接。步骤如下：

1. 该容器的启动脚本为 /opt/cpm/bin/bootstrap-postgres-ha.sh，因此搜索该启动脚本
```
# docker ps|grep bootst
de02a34bc7dd        f76ab5247544                       "/opt/cpm/bin/bootst…"   About an hour ago   Up About an hour                               k8s_database_mycluster-9b6b9799b-tqq8p_pgouser1_ea171fb9-0623-4e76-a6d5-28d2a72eeb9d_0
```

容器id 为 第一列信息 ：de02a34bc7dd

2. 进入该容器
```
# docker exec -it de02a34bc7dd /bin/bash
```

3. 登录数据库，调整用户密码
```
bash-4.2$ psql -p 5432
psql (11.6)
Type "help" for help.

postgres=# alter user testuser password 'xxxxxx';
ALTER ROLE

postgres=# \l+
                                                                    List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   |  Size   | Tablespace |                Description                 
-----------+----------+----------+-------------+-------------+-----------------------+---------+------------+--------------------------------------------
 postgres  | postgres | UTF8     | en_US.utf-8 | en_US.utf-8 |                       | 7709 kB | pg_default | default administrative connection database
 template0 | postgres | UTF8     | en_US.utf-8 | en_US.utf-8 | =c/postgres          +| 7537 kB | pg_default | unmodifiable empty database
           |          |          |             |             | postgres=CTc/postgres |         |            | 
 template1 | postgres | UTF8     | en_US.utf-8 | en_US.utf-8 | =c/postgres          +| 7537 kB | pg_default | default template for new databases
           |          |          |             |             | postgres=CTc/postgres |         |            | 
 userdb    | postgres | UTF8     | en_US.utf-8 | en_US.utf-8 | =Tc/postgres         +| 7709 kB | pg_default | 
           |          |          |             |             | postgres=CTc/postgres+|         |            | 
           |          |          |             |             | testuser=CTc/postgres |         |            | 
(4 rows)

postgres=# \du
                                    List of roles
  Role name  |                         Attributes                         | Member of 
-------------+------------------------------------------------------------+-----------
 crunchyadm  |                                                            | {}
 postgres    | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 primaryuser | Replication                                                | {}
 testuser    |                                                            | {}

```

4. 修改密码后，可使用 虚拟ip访问了
退出该容器，使用psql连接虚拟ip访问

```
# psql -h 172.30.17.10 -p 5432 -d userdb -U testuser
Password for user testuser: 
psql (11.5, server 11.6)
Type "help" for help.

userdb=> 
```

5. 也可以使用k8s的CLUSTER-IP 访问
```
--获取CLUSTER-IP的地址
# kubectl get service -n pgouser1
NAME                             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                                         AGE
mycluster                        ClusterIP   10.254.230.242   <none>        5432/TCP,10000/TCP,2022/TCP,9187/TCP,8009/TCP   74m
mycluster-backrest-shared-repo   ClusterIP   10.254.122.152   <none>        2022/TCP                                        74m

--通过CLUSTER-IP访问postgresql服务
# psql -h 10.254.230.242 -p 5432 -d userdb -U testuser
Password for user testuser: 
psql (11.5, server 11.6)
Type "help" for help.

userdb=> 
```

# 总结
官方提供的postgresql镜像已部署成功，后续在使用/ha切换和其他一些方面，仍需测试验证。

另外，AntDB单机版如何部署到k8s，需要结合本次经验从头开始探索，主要涉及的镜像较多，且k8s原理复杂，且两者需要结合考虑，难度不小。

# 参考
AntDB QQ群号：496464280

[AntDB github链接](https://github.com/ADBSQL)