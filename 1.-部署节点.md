本章节展示如何准备运行环境和运行KEEP的两种节点，ECDSA和Beacon节点，使大家能够自己动手运行KEEP网络节点。  
大致分三步：准备工作，包括云主机、钱包和Infura帐号；获取水龙头并进行相关的配置；启动节点并查看运行状态。  
Enjoy it !
***

## 目录
  * [创建云主机VPS](#创建云主机VPS)
  * [创建以太访钱包](#创建以太访钱包)
  * [导入钱包到MetaMask](#导入钱包到MetaMask)
  * [获取水龙头](#获取水龙头)
  * [创建Infura帐号](#创建Infura帐号)
  * [准备节点配置](#准备节点配置)
  * [运行节点](#运行节点)

***
### 创建云主机VPS
因为性价比和易操作性，我们选择Vultr公有云的VPS。  
  * 首先注册一个帐号[vultr.com](https://www.vultr.com/?ref=8661389)。
  * 然后点选“Deploy a new server”，选择主机类型为：2 CPU,4GB RAM,80GB SSD，操作系统为Ubuntu 18.04，机房地址选择东京，点选“Deploy Now”。
  * 最后云主机启动成功后，记录下IP地址和登陆密码，后面ssh登陆操作系统时需要。
<div align=center><img width="650" height="400" src="https://github.com/aquariusluo/keep-network/blob/master/keep-snapshot-3.png"/></div>

***
### 创建以太访钱包
  *  打开myetherwallet创建一个以太坊的钱包[myetherwallet.com](https://www.myetherwallet.com/create-wallet)
  *  选择从Keystore文件创建。
  *  下载并保存Keystore文件到本地，后面会用到。
<div align=center>
  <img width="650" height="400" src="https://github.com/aquariusluo/keep-network/blob/master/images/keep-snapshot-4.png"/>
</div>

***
### 导入钱包到MetaMask
  *  在Chrome浏览器中，安装以太坊钱包插件[MetaMask](https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn)
  *  选择从JSON文件导入之前创建好的以太坊钱包帐号。
<div align=left ><img width="200" height="350" src="https://github.com/aquariusluo/keep-network/blob/master/images/keep-snapshot-5.png"/>
</div>   


  *  切换到以太坊的Ropsten测试网。
<div align=left ><img width="200" height="350" src="https://github.com/aquariusluo/keep-network/blob/master/images/keep-snapshot-6.png"/>
</div>

***
### 获取水龙头
这里需要申请获取KEEP和ETH的水龙头，即测试代币。  
  *  从这里获取KEEP的水龙头:
     https://us-central1-keep-test-f3e0.cloudfunctions.net/keep-faucet-ropsten?account=填入你创建的钱包地址
  *  从这里获取ETH的水龙头:
     https://faucet.ropsten.be

### 创建Infura帐号
Infura是以太坊轻节点服务，不用下载全节点以太坊的钱包。
  *  Infura注册地址：[infura.io](https://infura.io/register)
  *  分别创建ECDSA和Beacon的两个项目，点击“Create new project”，并且切换到ropsten测试网。
  *  分别记下两个项目的Project ID、和两个ENDPOINTS地址，后面配置文件时需要用。
<div align=center ><img width="650" height="400" src="https://github.com/aquariusluo/keep-network/blob/master/images/keep-snapshot-7.png"/>
</div>

***
### 准备节点配置
在VPS上新建一个KEEP目录，并上传下面的[Beacon和ECDSA](https://github.com/aquariusluo/keep-network/tree/master/config)目录。  
VPS上的目录结构为:  
> KEEP
>> beacon
>>> config  
>>> persistence
***

>> ECDSA  
>>> config  
>>> persistence  
***
配置以下文件：  
  *  分别修改两个config.toml文件中的：Project ID、ETH Wallet address和VPS server Public IP   
  *  修改keep-ecdsa-operator-account-address.txt和keep-beacon-operator-account-address.txt的内容为钱包地址 
  *  修改eep-ecdsa-operator-account-password.txt和eep-beacon-operator-account-password.txt的内容为钱包密码  
  *  keep-ecdsa-operator-account-keyfile和keep-beacon-operator-account-keyfile均为创建钱包时保存的keystore文件  

***
### 运行Random Beacon和ECDSA节点
使用ssh工具登陆上VPS后，配置以下环境变量，并且安装Docker：
```bash  
sudo ufw allow 22 
sudo ufw allow 3919 
sudo ufw allow 3920  
sudo ufw enable 
sudo apt-get update  
sudo apt-get remove docker docker-engine docker.io  
sudo apt install docker.io curl -y  
sudo systemctl start docker 
sudo systemctl enable docker 
sudo docker --version 
```
到此为止，我们已经完成了运行节点前所有的准备工作。Amazing ! 让我们开始运行节点吧！  
对于Beacon节点，请运行以下命令:  
```bash
export KEEP_ACCOUNT_PASSWORD=$(cat ~/keep/beacon/config/keep-beacon-operator-account-password.txt)
export SERVER_IP=$(curl ifconfig.co)

cd ~/keep/beacon
sudo docker run -d \
     --entrypoint keep-client \
     --restart always \
     --volume ~/keep/beacon/persistence:/mnt/keep-beacon-client/persistence \
     --volume ~/keep/beacon/config:/mnt/keep-beacon-client/config \
     --env KEEP_ETHEREUM_PASSWORD=$KEEP_ACCOUNT_PASSWORD \
     --env LOG_LEVEL=debug \
     --name beacon-node \
     -p 3920:3919 \
     keepnetwork/keep-client:v1.3.0-rc --config /mnt/keep-beacon-client/config/config.toml start
```

对于ecdsa节点，请运行以下命令: 
```bash
cd ~/keep/ecdsa
sudo docker run -d \
    --entrypoint keep-ecdsa \
    --restart always \
    --volume ~/keep/ecdsa/persistence:/mnt/keep-ecdsa-client/persistence \
    --volume ~/keep/ecdsa/config:/mnt/keep-ecdsa-client/config \
    --env KEEP_ETHEREUM_PASSWORD=$KEEP_ACCOUNT_PASSWORD \
    --env LOG_LEVEL=debug \
    --name ecdsa-node \
    -p 3919:3919 \
    keepnetwork/keep-client:v1.3.0-rc --config /mnt/keep-ecdsa-client/config/config.toml start
```
使用_sudo docker ps -a_查看beacon和ecdsa两个节点的运行状态。  
如果有问题，请使用_sudo docker logs beacon-node -f_或_sudo docker logs ecdsa-node -f_找出配置不对之处。  

到此，您的两个节点已经成功运行起来了，恭喜！
***



