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

Sam's [minifabric](https://github.com/SamYuan1990/minifabric/tree/ToolSample) fork

Sam's [stupid](https://github.com/SamYuan1990/stupid/tree/docker) fork

[shell](https://github.com/SamYuan1990/minifabric/blob/ToolSample/ci.sh)

# 步骤

prepareConfig.sh:

```
#!/usr/bin/env bash
set -ex

cat > spec.yaml << EOF
fabric:
  cas:
  - "ca1.org0.example.com"
  - "ca1.org1.example.com"
  peers: 
  - "peer1.org0.example.com"
  - "peer2.org0.example.com"
  - "peer1.org1.example.com"
  - "peer2.org1.example.com"
  orderers:
  - "orderer1.example.com"
  - "orderer2.example.com"
  - "orderer3.example.com"
  settings:
    ca:
      FABRIC_LOGGING_SPEC: INFO
    peer:
      FABRIC_LOGGING_SPEC: INFO
    orderer:
      FABRIC_LOGGING_SPEC: INFO
  goproxy: "https://goproxy.cn,direct"
  BatchTimeout: $1s
  MaxMessageCount: $2
  AbsoluteMaxBytes: $3 MB
  PreferredMaxBytes: $4 KB
  ### use go proxy when default go proxy is restricted in some of the regions.
  ### the default goproxy
  # goproxy: "https://proxy.golang.org,direct"
  ### the goproxy in China area
  # goproxy: "https://goproxy.cn,direct"
EOF
```

ci.sh

```
#!/usr/bin/env bash
set -ex

#build script if your needed, please build muanually
docker build -t hfrd/minifab:latest .
git clone https://github.com/SamYuan1990/stupid.git && cd stupid && git checkout docker
docker build -t stupid:latest . && cd ..

echo -e "Chaincode\t|BatchTimeout\t|MaxMessageCount\t|AbsoluteMaxBytes\t|PreferredMaxBytes\t|TPS\t|\n" >> rs.out
txnumber=$1
cooldown=$2
chaincode=sample
# ref Fair and Efficient Gossip in Hyperledger Fabric https://docs.qq.com/pdf/DVWRaU3lSU0RRV0xm
for BatchTimeout in 0.75 # 1 2 1.5
do
    # ref Performance Modeling of Hyperledger Fabric https://docs.qq.com/pdf/DR2NTYWxNdGNwbUVt https://docs.qq.com/pdf/DR2NTYWxNdGNwbUVt
    for MaxMessageCount in 10 # 40 80 120
    do
        for AbsoluteMaxBytes in 2
        do
            # ref How to Databasify a Blockchain the Case of Hyperledger Fabric https://docs.qq.com/pdf/DVUJnbkFlUVduZExq
            for PreferredMaxBytes in 256 # 512 1024
            do
            #Prepare config for gensis block
            ./prepareConfig.sh $BatchTimeout $MaxMessageCount $AbsoluteMaxBytes $PreferredMaxBytes -n $chaincode
            #deploy your fabric network by minifab
            ./minifab up
            #start stupid for performance testing
            docker run --name stupid --network minifab -v $PWD:/tmp  stupid stupid /tmp/config.yaml $txnumber
            #echo "libgcc-4.8.5-4.h5.x86_64.rpm" | grep -Eo "[0-9]+\.[0-9]+.*x86_64"
            export tps=$(docker logs stupid --tail 1| cut -d ":" -f 4)
            echo -e "$chaincode\t|$BatchTimeout\t|$MaxMessageCount\t|$AbsoluteMaxBytes\t|$PreferredMaxBytes\t|$tps\t|\n" >> rs.out
            #clean up network by minifab
            ./minifab cleanup
            #cool down
            sleep $cooldown
            done
        done
    done
done
cat rs.out
```

output sample:

```
cat rs.out
Chaincode	|BatchTimeout	|MaxMessageCount	|AbsoluteMaxBytes	|PreferredMaxBytes	|TPS	|

sample	|2	|10	|99	|512	| 152.108578	|

sample	|3	|10	|99	|512	| 143.474973	|
```

# 细节 

### 多机器部署(目前是手动部署，后续更新自动化部署方案)

0. ubuntu系统最好是18.04以上的.

1. `mkdir -p ~/mywork && cd ~/mywork && curl -o minifab -sL https://tinyurl.com/twrt8zv && chmod +x minifab`
2. `sudo cp minifab /usr/bin/`
3. spec.yaml(在orderer和org0的主机上创建spec.yaml文件)

```yaml
fabric:
orderers:
- "orderer.example.com"
peers: 
- "peer1.org0.example.com"
- "peer2.org0.example.com"
settings:
peer:
FABRIC_LOGGING_SPEC: INFO
orderer:
FABRIC_LOGGING_SPEC: INFO
```

4. spec.yaml(在orderer和org0的主机上创建spec.yaml文件)

```yaml
fabric:
peers: 
- "peer1.org1.example.com"
- "peer2.org1.example.com"
settings:
peer:
FABRIC_LOGGING_SPEC: INFO
```

5. `minifab up -e true -i 1.4.8`（在org1的主机上）
6. `minifab netup -e true -i 1.4.8 -o org1.example.com `(在orderer和org0的主机上)
7. `minifab channelquery`(在orderer和org0的主机上)
8. `minifab profilegen`(在orderer和org0的主机上)
9. `scp /vars/progiles/endpoints.yaml hostname@ip:/home/xxxx/mywork/vars`(在orderer和org0的主机上)
10. `minifab nodeimport`(在org1的主机上)
11. 拷贝JoinRequest_org1-example-com.json中的信息到第一个主机中的/vars/mychannel_config.json上，在

```yaml
{
    "channel_group": {
    "groups": {
      "Application": {
        "groups": #后面填写，跟org0的对应即可
    

#同时将下面位置的version改成2
        "version": "2"
      },
      "Orderer": {

```

12. `minifab channelsign,channelupdate`(在orderer和org0的主机上)
13. `minifab join -c mychannel`
14. `minifab install  -n simple -l go`(go是链码语言)（两台都要安装）
15. `minifab instantiate`（任意一台实例化就行，其他的query一下，链码就起来了）
16. `minifab invoke -p '"query","a"'`

###  自定义合约 

1. 将chaincode放在需要安装的机器上的var/chaincode/{chaincodename}/go(node/java)/{chaincode代码}
2. 在所有需要安装的链码的机器上运行 minifab install  -n {chaincodename} -l go (go是链码语言)
3. `minifab instantiate -p ''`（任意一台实例化就行，其他的query一下，链码就起来了, ''中可以填写实例化参数）
4. `minifab invoke -p ''`（''中可以填写实例化参数）

###  监控 

后续增加

# FAQ

baas support?
minifabric which base on ansible able to deploy fabric via docker. so we don't supports baas so far.

# 联系方式

| Name       | Mail                  |
| ---------- | --------------------- |
| Sam        | yy19902439@126.com    |
| limingxuan | limingxuan2@iie.ac.cn |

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

Sam's [minifabric](https://github.com/SamYuan1990/minifabric/tree/ToolSample) fork

Sam's [stupid](https://github.com/SamYuan1990/stupid/tree/docker) fork

[shell](https://github.com/SamYuan1990/minifabric/blob/ToolSample/ci.sh)

# Steps

prepareConfig.sh:

```
#!/usr/bin/env bash
set -ex

cat > spec.yaml << EOF
fabric:
  cas:
  - "ca1.org0.example.com"
  - "ca1.org1.example.com"
  peers: 
  - "peer1.org0.example.com"
  - "peer2.org0.example.com"
  - "peer1.org1.example.com"
  - "peer2.org1.example.com"
  orderers:
  - "orderer1.example.com"
  - "orderer2.example.com"
  - "orderer3.example.com"
  settings:
    ca:
      FABRIC_LOGGING_SPEC: INFO
    peer:
      FABRIC_LOGGING_SPEC: INFO
    orderer:
      FABRIC_LOGGING_SPEC: INFO
  goproxy: "https://goproxy.cn,direct"
  BatchTimeout: $1s
  MaxMessageCount: $2
  AbsoluteMaxBytes: $3 MB
  PreferredMaxBytes: $4 KB
  ### use go proxy when default go proxy is restricted in some of the regions.
  ### the default goproxy
  # goproxy: "https://proxy.golang.org,direct"
  ### the goproxy in China area
  # goproxy: "https://goproxy.cn,direct"
EOF
```

ci.sh

```
#!/usr/bin/env bash
set -ex

#build script if your needed, please build muanually
docker build -t hfrd/minifab:latest .
git clone https://github.com/SamYuan1990/stupid.git && cd stupid && git checkout docker
docker build -t stupid:latest . && cd ..

echo -e "Chaincode\t|BatchTimeout\t|MaxMessageCount\t|AbsoluteMaxBytes\t|PreferredMaxBytes\t|TPS\t|\n" >> rs.out
txnumber=$1
cooldown=$2
chaincode=sample
# ref Fair and Efficient Gossip in Hyperledger Fabric https://docs.qq.com/pdf/DVWRaU3lSU0RRV0xm
for BatchTimeout in 0.75 # 1 2 1.5
do
    # ref Performance Modeling of Hyperledger Fabric https://docs.qq.com/pdf/DR2NTYWxNdGNwbUVt https://docs.qq.com/pdf/DR2NTYWxNdGNwbUVt
    for MaxMessageCount in 10 # 40 80 120
    do
        for AbsoluteMaxBytes in 2
        do
            # ref How to Databasify a Blockchain the Case of Hyperledger Fabric https://docs.qq.com/pdf/DVUJnbkFlUVduZExq
            for PreferredMaxBytes in 256 # 512 1024
            do
            #Prepare config for gensis block
            ./prepareConfig.sh $BatchTimeout $MaxMessageCount $AbsoluteMaxBytes $PreferredMaxBytes -n $chaincode
            #deploy your fabric network by minifab
            ./minifab up
            #start stupid for performance testing
            docker run --name stupid --network minifab -v $PWD:/tmp  stupid stupid /tmp/config.yaml $txnumber
            #echo "libgcc-4.8.5-4.h5.x86_64.rpm" | grep -Eo "[0-9]+\.[0-9]+.*x86_64"
            export tps=$(docker logs stupid --tail 1| cut -d ":" -f 4)
            echo -e "$chaincode\t|$BatchTimeout\t|$MaxMessageCount\t|$AbsoluteMaxBytes\t|$PreferredMaxBytes\t|$tps\t|\n" >> rs.out
            #clean up network by minifab
            ./minifab cleanup
            #cool down
            sleep $cooldown
            done
        done
    done
done
cat rs.out
```

output sample:

```
cat rs.out
Chaincode	|BatchTimeout	|MaxMessageCount	|AbsoluteMaxBytes	|PreferredMaxBytes	|TPS	|

sample	|2	|10	|99	|512	| 152.108578	|

sample	|3	|10	|99	|512	| 143.474973	|
```

# tips/details

### deploy my fabric network on multiple machine

0. The ubuntu system is better than 18.04.

1. `mkdir -p ~/mywork && cd ~/mywork && curl -o minifab -sL https://tinyurl.com/twrt8zv && chmod +x minifab`
2. `sudo cp minifab /usr/bin/`
3. spec.yaml(Create spec.yaml file on the host of orderer and org0)

```yaml
fabric:
orderers:
- "orderer.example.com"
peers: 
- "peer1.org0.example.com"
- "peer2.org0.example.com"
settings:
peer:
FABRIC_LOGGING_SPEC: INFO
orderer:
FABRIC_LOGGING_SPEC: INFO
```

4. spec.yaml(Create a spec.yaml file on the host of orderer and org0)

```yaml
fabric:
peers: 
- "peer1.org1.example.com"
- "peer2.org1.example.com"
settings:
peer:
FABRIC_LOGGING_SPEC: INFO
```

5. `minifab up -e true -i 1.4.8`（On the host of org1）
6. `minifab netup -e true -i 1.4.8 -o org1.example.com `(On the host of orderer and org0)
7. `minifab channelquery`(On the host of orderer and org0)
8. `minifab profilegen`(On the host of orderer and org0)
9. `scp /vars/progiles/endpoints.yaml hostname@ip:/home/xxxx/mywork/vars`(On the host of orderer and org0)
10. `minifab nodeimport`(On the host of org1)
11. Copy the information in JoinRequest_org1-example-com.json to /vars/mychannel_config.json in the first host,

```yaml
{
    "channel_group": {
    "groups": {
      "Application": {
        "groups": #Fill in it, the same format as org0
    

#Change version to 2
        "version": "2"
      },
      "Orderer": {

```

12. `minifab channelsign,channelupdate`(On the host of orderer and org0)
13. `minifab join -c mychannel`
14. `minifab install  -n simple -l go`(Both hosts must be installed. go is the language of chaincode)
15. `minifab instantiate`（Execute instantiation operation on any host, other hosts execute query）
16. `minifab invoke -p '"query","a"'`

###  customer chaincode

1. Put the chaincode in` var/chaincode/{chaincodename}/go(node/java)/{chaincode code}`
2. ` minifab install  -n {chaincodename} -l go` (Both hosts must be installed. go is the language of chaincode)
3. `minifab instantiate -p ''`（Execute instantiation operation on any host, other hosts execute query,` ''`can be filled in instantiation parameters）
4. `minifab invoke -p ''`（` ''`can be filled in instantiation parameters）

###  monitoring

TODO

# FAQ

baas support?
minifabric which base on ansible able to deploy fabric via docker. so we don't supports baas so far.

# Email

| Name       | Mail                  |
| ---------- | --------------------- |
| Sam        | yy19902439@126.com    |
| limingxuan | limingxuan2@iie.ac.cn |

---

# 