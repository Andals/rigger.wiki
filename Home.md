# 概述

rigger是一个项目环境搭建工具，用于解决多人开发时的统一环境配置问题

# 使用方法

需要[gpm](https://github.com/Andals/gpm)

## 部署

```
git@github.com:Andals/rigger.git
cd rigger
andals-gpm install
./deploy/deploy.sh host1 host2 ...
```

这会将rigger工具安装至目标主机的/usr/local/bin下

## 项目中使用

首先，需要填写指导rigger执行所需要的配置文件，详见：[rigger配置文件](https://github.com/Andals/rigger/wiki/rigger%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

运行：

```
rigger -rconfDir=/home/ligang/go/src/rigger/demo/conf/rigger/ prjHome=/home/ligang/go/src/rigger/demo
```