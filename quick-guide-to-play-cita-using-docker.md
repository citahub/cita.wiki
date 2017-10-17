# purpose #
简化CITA的多机部署,帮助用户快速搭建CITA运行环境

# 目标用户 #
* 区块链应用的开发者
* 区块链应用的运维人员

# 操作指导 #
## 安装docker及docker-compose ##
```
#!shell
sudo apt-get install docker docker-compose  docker.io
```
国内访问hub.docker.com可采用镜像加速:
```
#!shell
sudo cat > /etc/docker/daemon.json  << EOF
{
  "registry-mirror": [ "https://registry.docker-cn.com" ]
}
EOF
```

## 获取CITA镜像 ##
### 直接从hub.docker.com拉取
```
#!shell
docker pull cryptape/play
```

### 从发布件构建 ###
#### 从二进制发布件构建 ###
```
#!shell
wget https://github.com/cryptape/cita/releases/cita-v0.1.0.tar.bz2
tar xf cita-v0.1.0.tar.bz2
cd cita
scripts/build_image_from_binary.sh 
```

完成后可以通过`docker images`找到`cryptape/play`的docker镜像.

#### 从源码编译生成发布件 ####
```
#!shell
git clone http://github.com/cryptape/cita
cd cita
scripts/build_image_from_source.sh 
```

## 生成配置数据 ##
```
#!shell
docker-compose -f scripts/docker-compose.yaml run admin
```

## 启动4个节点 ##
```
#!shell
docker-compose -f scripts/docker-compose.yaml up node0 node1 node2 node3
```

## 关闭节点 ##
```
#!shell
# stop single node
docker-compose -f scripts/docker-compose.yaml stop node0
# start single node
docker-compose -f scripts/docker-compose.yaml start node0
# power down all nodes
docker-compose -f scripts/docker-compose.yaml down 
```
