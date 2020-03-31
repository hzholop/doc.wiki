查看系统版本
uname -r
执行 yum update
卸载旧版本docker
yum -y  remove docker  docker-common docker-selinux docker-engine
设置yum源
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum-config-manager  --add-repo  http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo #阿里云yum源
查看所有仓库中所有docker版本，并选择特定版本安装
yum list docker-ce --showduplicates | sort -r

5)安装docker

yum install -y docker-ce  #由于repo中默认只开启stable仓库，故这里安装的是最新稳定版17.12.0
出现错误时安装dnf install https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm

yum install  -y <FQPN>  # 例如：sudo yum install docker-ce-17.12.0.ce
启动docker并加入开机启动
systemctl start docker
systemctl enable docker
启动或安装rancher
docker run -d --restart=always -p 9000:9000 rancher/server