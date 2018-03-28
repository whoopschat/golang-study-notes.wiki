Based on `CentOS_7.0_X64`

### 环境依赖
```
yum -y install make gcc gcc-c++ kernel-devel m4 ncurses-devel openssl-devel unixODBC-devel
```
### 首先下载资源
```
wget https://storage.googleapis.com/golang/go1.6.3.linux-amd64.tar.gz
```
### 解压到 /usr/local 目录
```
tar -zxvf go1.6.3.linux-amd64.tar.gz -C /usr/local/
```
### 创建链接
```
ln -s /usr/local/go/bin/* /usr/local/bin/
```
### 测试
```
go help
```