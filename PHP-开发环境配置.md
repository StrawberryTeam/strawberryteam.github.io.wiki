## 开发环境总述

* Centos 7.x + 64bit / Ubuntu 14.x + 64bit
* Nginx
* php 5.5 / php 5.6 (Strawframework 1.x 版本及以下) | php 7.2 (Strawframework 2.x 版本及以上)
* Mysql 5.5 - 5.7 (Strawframework 1.x 版本及以下) | Mysql 8.0 + (Strawframework 2.x 版本及以上)
* Mongodb 2.4 (Strawframework 0.x) | 3.x (Strawframework 1.x) | 4.x + (Strawframework 2.x 版本及以上)
* Redis
* php mongodb 扩展 php mongo 扩展 php redis 扩展



## 使用一键部署包安装在本机

### 开发环境软件简述
```bash
 nginx: /usr/bin/nginx /usr/bin/X11/nginx /usr/local/nginx
 /usr/local/nginx/conf/vhost

 mysql: /usr/bin/mysql /etc/mysql /usr/lib/mysql /usr/bin/X11/mysql /usr/include/mysql /usr/local/mysql /usr/share/mysql
 log-error=/var/log/mysqld.log
 /etc/my.cnf

 mongo: /usr/bin/mongo /usr/bin/X11/mongo /usr/share/man/man1/mongo.1.gz
 dbPath: /var/lib/mongodb
 /etc/mongod.conf

 php: /usr/bin/php /usr/bin/X11/php /usr/local/php
 /usr/local/php/etc/php.ini
```
>服务启动
```bash
service nginx start|stop|restart

service php-fpm start|stop|restart

service mysql start|stop|restart

service mongod start|stop|restart
```

### Windows 环境 首先安装 git for windows

#### 完成服务器认证

>_Windows 10 请先安装 [VirtualBox-5.1.26-117224-Win](http://cms-2017.cdn.xwg.cc/VirtualBox-5.1.26-117224-Win.exe) 在继续操作_

* 安装 Vagrnat 客户端 http://cms-2017.cdn.xwg.cc/vagrant_1.9.7_x86_64.msi

* 下载 php.dev.box  开发环境包 _停止下载_

* 至 php.dev.box 包目录 右键 选择 Git Bash Here

```bash
 vagrant box add php.dev ./php.dev.box # 导入包
 vagrant init php.dev # 初始化包
```

* 修改本目录生成文件 Vagrantfile

```bash
 Vagrant.configure("2") do |config|
   # your package name
   config.vm.box = "php.dev"
   # 增加内存至 2048M
   config.vm.provider "virtualbox" do |v|
     v.memory = 512
   end
   # 固定 ip 
   config.vm.network "private_network", ip: "192.168.56.102"
   ### 80端口可以不设置映射至本机，host 绑定至 192.168.56.102 固定 ip 上即可，如果映射至本机即可绑定至 127.0.0.1 同理 3306 27017 端口如需映射增加该配置即可, 大于 1024 端口 需要加入 auto_correct, 如 config.vm.network :forwarded_port, guest: 9001, host: 9001, auto_correct: true ###
   # 80端口 映射
   config.vm.network :forwarded_port, guest: 80, host: 80
   # 本机的 磁盘映射
   config.vm.synced_folder "C:/Users/zackl/Sites", "/home/wwwroot" # web 环境目录
   config.vm.synced_folder "C:/Users/zackl/Sites/_config", "/usr/local/nginx/conf/vhost" # nginx 配置文件目录至本机
   ### 如需将 nginx 配置文件目录放在本机，需要配置以下项目 ###
   # 配置重启nginx 等待磁盘映射加载完成后 重新读取配置文件
   $script = <<-SCRIPT
     sudo service nginx restart > /dev/null 2>&1
   SCRIPT
   config.vm.provision "shell", inline: $script, run: "always"
 end
```

到此配置全部完成

* 启动环境
```bash
 vagrant up
```

等待启动完成

* ssh 连接
```bash
 vagrant ssh
```

* 查看 ssh 连接key
```bash
 vagrant ssh-config

 Host default
  HostName 127.0.0.1
  User vagrant
  Port 2222
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  # 使用该 key 进行登录 
  IdentityFile C:/Users/zackl/Documents/Vagrant/php.dev/.vagrant/machines/default/virtualbox/private_key
  IdentitiesOnly yes
  LogLevel FATAL
```

* 编辑 nginx 配置文件 禁止静态文件缓存 
```bash
 vim /usr/local/nginx/conf/nginx.conf
```
 29行 或 查找 sendfile
 将原sendfile on; 改为 sendfile off; 保存并重新配置 nginx 即可

* 关机
```bash
 vagrant halt
```

* 重新启动虚拟环境
```bash
 vagrant reload
```

* 绑定 hosts
```bash
 192.168.56.102 winterspring0.xwg.cc
```

>Windows 下可建立 start.cmd 快速开启
 创建 start.cmd 文本文件 加入
```bash
 vagrant up
```
>使用该脚本即可启动主机，创建该脚本快捷方式加入启动项实现自启动

>创建关闭脚本 close.cmd 文本文件 加入
```bash
 vagrant halt
 shutdown -s # 关闭主机后 直接关机
```
>启动该脚本即可快速关闭主机

>其他系统创建文本文件 start.sh

>直接加入启动项 
```bash
 vim /etc/rc.local
 vagrant up &
```


>_相关软件包 与 在线开发环境相同，service 服务需要 sudo 权限_

## Clone From git

### Git For Windows 安装

http://cms-2017.cdn.xwg.cc/Git-2.13.3-64-bit.exe

安装选项 选择 Use Git from Git Bash only 时 以下所有内容需要在 右键 - Git Bash Here 内操作

选项其他选项可在 命令提示符 下操作

推荐使用 _第二选项_ 进行安装

![](https://strawberryteam.github.io/images/git_install.png)


### 服务器 认证

1. 生成 ssh-key 
```bash
 ssh-keygen -t rsa -b 4096 -C "YOUR_NAME@email.com"
```

2. 按三次回车，全部使用默认设置

3. 复制您的 key 内容 并提交至管理员，完成认证，获取 YOUR_NAME (注意本内容没有换行符)
```bash
 notepad ~/.ssh/id_rsa.pub
```

4. 创建服务器别名
```bash
 vim ~/.ssh/config
```

5. 添加以下内容 (此项目于 Strawberry Team 暂不需要)
```bash
 Host dev
 Hostname IP
 Port 22
 User YOUR_NAME
 Identityfile ~/.ssh/id_rsa

 Host devgit
 Hostname IP
 Port 22
 User git
 Identityfile ~/.ssh/id_rsa
```
保存并退出 :wq 

>即 dev 别名为您的在线开发账号 您的工作目录为 /home/USERNAME 或 ~ ， devgit 别名为您的 git 账号拥有提交权限 （如果在 git 上使用 dev 别名只能 pull 不能 push！）

6. ssh 连接
```bash
 ssh dev
```

``` scp 连接
 scp d:/myfile dev:/home/
```

>git 检出

```bash
git clone https://github.com/project.git projectname
```

>每个项目包含的 strawframework 文件夹需要单独检出
```bash
 git clone https://github.com/zlizhe/strawframework.git
```