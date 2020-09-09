# 目标
实现一个自动起停并且基于特定Fabric Network寻找最优出块参数的工具集合

# 概要 Overview

我们使用基于ansible的minifabric来实现fabric网络在多主机上的部署， 并通过stupid工具进行压力测试。
我们每次都会部署基于同样背书策略，msp以及合约的网络，唯一不同的就是出块的参数。
```
BatchTimeout: 
- 3s
//  BatchSize:
MaxMessageCount: 
- 100
AbsoluteMaxBytes: 
-  10 MB
PreferredMaxBytes: 
- 1M
```

# 工具
[minifabric](https://github.com/litong01/minifabric)

[stupid](https://github.com/guoger/stupid)

[shell](https://github.com/SamYuan1990/minifabric/blob/ToolSample/ci.sh)

# 步骤
1. 脚本 shell script
2. 使用 config

# 细节 tips/details
1. 多机器部署 deploy my fabric network on multiple machine
2. 自定义合约 customer chaincode
3. 监控 monitoring

# FAQ
baas support?
minifabric which base on ansible able to deploy fabric via docker. so we don't supports baas so far.

# 联系方式 Contract
姓名/邮箱 Name/Mail

Sam/yy19902439@126.com 

limingxuan/limingxuan2@iie.ac.cn

--- 

# Goal
A way to auto start/stop a specific Fabric network including msp, chaincode and try to find out a group of envelop parameters to get best TPS as possible.

# Overview
We use minifabric to deploy and redeploy fabric network on multiple VMs and use stupid tool for performance testing.
For each turns of test, we will deploy a network within sample endorsement policy, msp, and chaincode. The different between each turn is the envelop logic, as
```
BatchTimeout: 
- 3s
//  BatchSize:
MaxMessageCount: 
- 100
AbsoluteMaxBytes: 
-  10 MB
PreferredMaxBytes: 
- 1M
```
# Tools
[minifabric](https://github.com/litong01/minifabric)

[stupid](https://github.com/guoger/stupid)

[shell](https://github.com/SamYuan1990/minifabric/blob/ToolSample/ci.sh)

