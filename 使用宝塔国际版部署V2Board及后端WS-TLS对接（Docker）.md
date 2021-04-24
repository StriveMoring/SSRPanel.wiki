# 前端的搭建
## 1.安装aaPanel(宝塔国际版)
你需要在 aaPanel 选择你的系统获得安装方式。这里以 debian 作为系统环境进行安装。
```
wget -O install.sh http://www.aapanel.com/script/install-ubuntu_6.0_en.sh && bash install.sh
```
安装完成后我们登陆 aaPanel 进行环境的安装。

选择使用LNMP的环境安装方式勾选如下信息

> * ☑️ Nginx 1.17
> * ☑️ MySQL 5.6
> * ☑️ PHP 7.3

选择 Fast 快速编译后进行安装。

## 2.安装Redis
```
aaPanel 面板 > App Store > 找到PHP 7.3点击Setting > Install extentions > redis 进行安装。
```
## 3.解除被禁止的函数
```
aaPanel 面板 > App Store > 找到PHP 7.3点击Setting > Disabled functions 
将 putenv proc_open pcntl_alarm pcntl_signal 四个函数从列表中删除。
```
## 4.添加站点
```
aaPanel 面板 > Website > Add site。
```
> * 在 Domain 填入你指向服务器的域名
> * 在 Database 选择MySQL
> * 在 PHP Verison 选择PHP-73

## 5.安装V2Board

通过SSH登录到服务器后访问站点路径如：/www/wwwroot/你的站点域名。

以下命令都需要在站点目录进行执行。
```
# 删除目录下文件
chattr -i .user.ini
rm -rf .htaccess 404.html index.html .user.ini
```
执行命令从 Github 克隆到当前目录。
```
git clone https://github.com/v2board/v2board.git ./
```
执行命令下载 composer.phar 到当前目录。
```
wget https://getcomposer.org/download/1.9.0/composer.phar
```
执行命令进行包安装。
```
php composer.phar install
```
安装过程中报错或者无法继续安装的请分配 swap，宝塔可以使用linux工具分配2048MB即可。
执行命令安装V2board
```
php artisan v2board:install
```
根据提示完成安装

## 6.配置站点目录及伪静态
```
添加完成后编辑添加的站点 > Site directory > Running directory 选择 /public 保存。
```
```
添加完成后编辑添加的站点 > URL rewrite 填入伪静态信息。
```
```
location /downloads {
}

location / {  
    try_files $uri $uri/ /index.php$is_args$query_string;  
}

location ~ .*\.(js|css)?$
{
    expires      1h;
    error_log off;
    access_log /dev/null; 
}
```
## 7.配置定时任务
```
aaPanel 面板 > Cron。
```

> * 在 Type of Task 选择 Shell Script
> * 在 Name of Task 填写 v2board
> * 在 Period 选择 N Minutes 1 Minute
> * 在 Script content 填写 php /www/wwwroot/路径/artisan schedule:run

根据上述信息添加每1分钟执行一次的定时任务。

## 8.启动队列服务

V2board的邮件系统强依赖队列服务，你想要使用邮件验证及群发邮件必须启动队列服务。下面以aaPanel中nodejs的PM2服务来守护队列服务作为演示。
```
aaPanel 面板 > App Store > Deployment
```
找到PM2 Manager 4.2.2进行安装，安装完成后按照如下填写
> * 在 Project root directory 选择站点目录
> * 在 Startup file name 填写 pm2.yaml
> * 在 project name 填写 v2board

填写后点击Add添加即可运行。当然你也可以使用supervisor进行守护。
> * aaPanel在安装PM2的时候可能会造成问题无法安装，你可以手动进行PM2安装。如何安装可以参考Google

# Tips1:手动安装pm2
## 1.SSH终端安装 Node.js（依次执行）
```
curl -sL https://rpm.nodesource.com/setup_10.x | bash -
yum -y install nodejs
npm install -g n
n latest
n
node -v
```
## 2.安装pm2
```
npm install -g pm2
```
## 3.进入网站根目录
```
cd /www/wwwroot/v2board/ ##你自己的目录
```
4.添加启动文件为pm2.yaml，APP名称为v2board的守护队列服务
```
pm2 start pm2.yaml --name v2board
```

# Tips2:邮件系统的配置

本文使用BT/AA面板来操作
> 1.前往BT/AA面板的v2board的网站根目录

> 2.找到.env的文件，进入编辑

> 3.修改关于邮箱的部分 [gmail为例]
```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.gmail.com    ##你的邮箱的smtp服务器
MAIL_PORT=465               ##端口
MAIL_USERNAME=xxx@gmail.com ##你的邮箱用户名
MAIL_PASSWORD=key16.cn      ##密码
MAIL_ENCRYPTION=ssl         ##加密方式
MAIL_FROM_ADDRESS=          ##邮箱地址
MAIL_FROM_NAME=             ##邮箱名字
MAILGUN_DOMAIN=             ##空着
MAILGUN_SECRET=             ##空着
```

## 常见问题:
```
Q：500错误
A：检查站点根目录权限，递归755，保证目录有可写文件的权限，
也有可能是Redis扩展没有安装或者Redis没有按照造成的。
你可以通过查看stroage/logs下的日志来排查错误或者开启debug模式。

Q:邮件无法发出
A:请检查pm2服务是否启动成功，
如果确定启动成功还是无法发送请尝试更改配置文件邮件部分
将 MAIL_FROM_NAME 的值配置的与 MAIL_FROM_ADDRESS 相同，
另外配置完邮箱需要执行
php artisan config:cache
重新缓存一下配置信息
```
# 后端的搭建(WS-TLS模式-Docker版)

通过SSH工具访问服务器
CentOS 禁用 SELinux
```
sed -i 's/enforcing/disabled/g' /etc/selinux/config /etc/selinux/config
# 修改完之后需要重启系统
reboot
```
## 1.获取root权限
```
sudo -i
```
## 2.安装wget组件
### CentOS/RHEL
```
yum -y install wget
```
### Debian/Ubuntu:
```
apt update
apt-get install -y wget
```
## 3.安装内核加速，推荐使用bbr plus。先安装内核，选择2，重启后，开启加速，选择19。
```
wget -N --no-check-certificate "https://github.000060000.xyz/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
```
## 4.同步时间。一般不需要，保险起见，还是同步一下
### CentOS/RHEL
```
yum -y install ntpdate
timedatectl set-timezone Asia/Shanghai
ntpdate ntp1.aliyun.com
```
### Debian/Ubuntu:
```
apt-get install -y ntp
service ntp restart
```
## 5.关闭防火墙。必须要做，否则一定不会成功(Debian/Ubuntu不需要操作)
```
systemctl disable firewalld
systemctl stop firewalld
```
## 6.安装并启动 Docker/docker-compose
### CentOS/RHEL
```
yum update -y && yum install curl -y
```
### Debian/Ubuntu:
```
apt-get update -y && apt-get install curl -y
```

```
curl -fsSL https://get.docker.com | bash
curl -L "https://github.com/docker/compose/releases/download/1.25.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod a+x /usr/local/bin/docker-compose
rm -f `which dc`
ln -s /usr/local/bin/docker-compose /usr/bin/dc

systemctl start docker
service docker start
systemctl enable docker.service
systemctl status docker.service
```
## 7.从GitHub获取后端源码。
### CentOS/RHEL
```
yum install -y git 2> /dev/null
git clone https://github.com/ColetteContreras/v2ray-poseidon.git
```
### Debian/Ubuntu:
```
apt-get install -y git
git clone https://github.com/ColetteContreras/v2ray-poseidon.git
```
## 8.修改配置文件。config.json 只需要修改三项。docker-compose.yml 需要修改四项。
### CentOS/RHEL
```
yum install nano
cd /root/v2ray-poseidon/docker/v2board/ws-tls
nano config.json
nano docker-compose.yml
```
### Debian/Ubuntu:
```
apt-get install -y nano
cd /root/v2ray-poseidon/docker/v2board/ws-tls
nano config.json
nano docker-compose.yml
```
 
> * "nodeId": // 面板里添加完节点后生成的自增ID
> * "webapi": "",// v2board 的域名信息
> * "token": "", // v2board 和 v2ray-poseidon 的通信密钥 
> * '服务端'修改为443
> * CloudFlare DNS下面填入你的CF帐号和Global API Key
> * #command: tls cloudflare youdomin.com 去掉前面的#号 后面改成自己的域名

## 9.启动Docker。
```
dc up -d
```
## 10.到此为止你已经全部设置好了。接下来我们来查看一下日志。
```
dc logs
```
## 11.如果填错信息，修改正确信息后需要重启docker。
```
dc restart
```
# 后端的搭建(直接运行版)
## 1. 安装
```
curl -L -s https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/install-release.sh | sudo bash
```
## 2. 配置
* 修改 /etc/v2ray/config.json
TCP 模式 参考配置
```
{
  "poseidon": {
    "panel": "v2board",         // 这一行必须存在，且不能更改
    "nodeId": 1,                // 你的节点 ID 和 v2board 里的一致
    "checkRate": 60,            // 每隔多长时间同步一次配置文件、用户、上报服务器信息
    "webapi": "http or https://YOUR V2BOARD DOMAIN",// v2board 的域名信息
    "token": "v2board token",   // v2board 和 v2ray-poseidon 的通信密钥

    "speedLimit": 0, // 节点限速 单位 字节/s 0 表示不限速
    "user": {
      "maxOnlineIPCount": 0,  // 用户同时在线 IP 数限制 0 表示不限制
      "speedLimit": 0         // 用户限速 单位 字节/s 0 表示不限速
    }
  }
}
```
WS-TLS 模式 参考配置，该模式需要手动生成 tls 证书
```
{
  "poseidon": {
    "panel": "v2board",         // 这一行必须存在，且不能更改
    "nodeId": 1,                // 你的节点 ID 和 v2board 里的一致
    "checkRate": 60,            // 每隔多长时间同步一次配置文件、用户、上报服务器信息
    "webapi": "http or https://YOUR V2BOARD DOMAIN",// v2board 的域名信息
    "token": "v2board token",   // v2board 和 v2ray-poseidon 的通信密钥

    "speedLimit": 0, // 节点限速 单位 字节/s 0 表示不限速
    "user": {
      "maxOnlineIPCount": 0,  // 用户同时在线 IP 数限制 0 表示不限制
      "speedLimit": 0         // 用户限速 单位 字节/s 0 表示不限速
    }
  }
}
```
## 3. 生成 tls 证书
```
1.2. 证书生成
TLS 是证书认证机制，所以使用 TLS 需要证书，证书也有免费付费的，同样的这里使用免费证书，证书认证机构为 Let's Encrypt。 证书的生成有许多方法，这里使用的是比较简单的方法：使用 acme.sh 脚本生成，本部分说明部分内容参考于acme.sh README。

证书有两种，一种是 ECC 证书（内置公钥是 ECDSA 公钥），一种是 RSA 证书（内置 RSA 公钥）。简单来说，同等长度 ECC 比 RSA 更安全,也就是说在具有同样安全性的情况下，ECC 的密钥长度比 RSA 短得多（加密解密会更快）。但问题是 ECC 的兼容性会差一些，Android 4.x 以下和 Windows XP 不支持。只要您的设备不是非常老的老古董，建议使用 ECC 证书。

以下将给出这两类证书的生成方法，请大家根据自身的情况自行选择其中一种证书类型。

证书生成只需在服务器上操作。

1.2.1. 安装 acme.sh
执行以下命令，acme.sh 会安装到 ~/.acme.sh 目录下。

$ curl  https://get.acme.sh | sh
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                               Dload  Upload   Total   Spent    Left  Speed
100   671  100   671    0     0    680      0 --:--:-- --:--:-- --:--:--   679
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                               Dload  Upload   Total   Spent    Left  Speed
100  112k  100  112k    0     0   690k      0 --:--:-- --:--:-- --:--:--  693k
[Fri 30 Dec 01:03:32 GMT 2016] Installing from online archive.
[Fri 30 Dec 01:03:32 GMT 2016] Downloading https://github.com/Neilpang/acme.sh/archive/master.tar.gz
[Fri 30 Dec 01:03:33 GMT 2016] Extracting master.tar.gz
[Fri 30 Dec 01:03:33 GMT 2016] Installing to /home/user/.acme.sh
[Fri 30 Dec 01:03:33 GMT 2016] Installed to /home/user/.acme.sh/acme.sh
[Fri 30 Dec 01:03:33 GMT 2016] Installing alias to '/home/user/.profile'
[Fri 30 Dec 01:03:33 GMT 2016] OK, Close and reopen your terminal to start using acme.sh
[Fri 30 Dec 01:03:33 GMT 2016] Installing cron job
no crontab for user
no crontab for user
[Fri 30 Dec 01:03:33 GMT 2016] Good, bash is found, so change the shebang to use bash as preferred.
[Fri 30 Dec 01:03:33 GMT 2016] OK
[Fri 30 Dec 01:03:33 GMT 2016] Install success!
安装成功后执行 source ~/.bashrc 以确保脚本所设置的命令别名生效。

如果安装报错，那么可能是因为系统缺少 acme.sh 所需要的依赖项，acme.sh 的依赖项主要是 netcat(nc)，我们通过以下命令来安装这些依赖项，然后重新安装一遍 acme.sh:

$ sudo apt-get -y install netcat
1.2.2. 使用 acme.sh 生成证书
证书生成
执行以下命令生成证书：

以下的命令会临时监听 80 端口，请确保执行该命令前 80 端口没有使用

$ sudo ~/.acme.sh/acme.sh --issue -d mydomain.me --standalone -k ec-256
[Fri Dec 30 08:59:12 HKT 2016] Standalone mode.
[Fri Dec 30 08:59:12 HKT 2016] Single domain='mydomain.me'
[Fri Dec 30 08:59:12 HKT 2016] Getting domain auth token for each domain
[Fri Dec 30 08:59:12 HKT 2016] Getting webroot for domain='mydomain.me'
[Fri Dec 30 08:59:12 HKT 2016] _w='no'
[Fri Dec 30 08:59:12 HKT 2016] Getting new-authz for domain='mydomain.me'
[Fri Dec 30 08:59:14 HKT 2016] The new-authz request is ok.
[Fri Dec 30 08:59:14 HKT 2016] mydomain.me is already verified, skip.
[Fri Dec 30 08:59:14 HKT 2016] mydomain.me is already verified, skip http-01.
[Fri Dec 30 08:59:14 HKT 2016] mydomain.me is already verified, skip http-01.
[Fri Dec 30 08:59:14 HKT 2016] Verify finished, start to sign.
[Fri Dec 30 08:59:16 HKT 2016] Cert success.
-----BEGIN CERTIFICATE-----
MIIEMTCCAxmgAwIBAgISA1+gJF5zwUDjNX/6Xzz5fo3lMA0GCSqGSIb3DQEBCwUA
MEoxCzAJBgNVBAYTAlVTMRYwFAYDVQQKEw1MZXQncyBFbmNyeXB0MSMwIQYDVQQD
ExpMZXQncyBFbmNyeXB0IEF1dGhvcml0eSBYMzAeFw0xNjEyMjkyMzU5MDBaFw0x
NzAzMjkyMzU5MDBaMBcxFTATBgNVBAMTDHdlYWtzYW5kLmNvbTBZMBMGByqGSM49
****************************************************************
4p40tm0aMB837XQ9jeAXvXulhVH/7/wWZ8/vkUUvuHSCYHagENiq/3DYj4a85Iw9
+6u1r7atYHJ2VwqSamiyTGDQuhc5wdXIQxY/YQQqkAmn5tLsTZnnOavc4plANT40
zweiG8vcIvMVnnkM0TSz8G1yzv1nOkruN3ozQkLMu6YS7lk/ENBN7DBtYVSmJeU2
VAXE+zgRaP7JFOqK6DrOwhyE2LSgae83Wq/XgXxjfIo1Zmn2UmlE0sbdNKBasnf9
gPUI45eltrjcv8FCSTOUcT7PWCa3
-----END CERTIFICATE-----
[Fri Dec 30 08:59:16 HKT 2016] Your cert is in  /root/.acme.sh/mydomain.me_ecc/mydomain.me.cer
[Fri Dec 30 08:59:16 HKT 2016] Your cert key is in  /root/.acme.sh/mydomain.me_ecc/mydomain.me.key
[Fri Dec 30 08:59:16 HKT 2016] The intermediate CA cert is in  /root/.acme.sh/mydomain.me_ecc/ca.cer
[Fri Dec 30 08:59:16 HKT 2016] And the full chain certs is there:  /root/.acme.sh/mydomain.me_ecc/fullchain.cer
-k 表示密钥长度，后面的值可以是 ec-256 、ec-384、2048、3072、4096、8192，带有 ec 表示生成的是 ECC 证书，没有则是 RSA 证书。在安全性上 256 位的 ECC 证书等同于 3072 位的 RSA 证书。

证书更新
由于 Let's Encrypt 的证书有效期只有 3 个月，因此需要 90 天至少要更新一次证书，acme.sh 脚本会每 60 天自动更新证书。也可以手动更新。

手动更新 ECC 证书，执行：

$ sudo ~/.acme.sh/acme.sh --renew -d mydomain.com --force --ecc
如果是 RSA 证书则执行：

$ sudo ~/.acme.sh/acme.sh --renew -d mydomain.com --force
由于本例中将证书生成到 /etc/v2ray/ 文件夹，更新证书之后还得把新证书生成到 /etc/v2ray。

1.2.3. 安装证书和密钥
ECC 证书
将证书和密钥安装到 /etc/v2ray 中：

$ sudo ~/.acme.sh/acme.sh --installcert -d mydomain.me --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key --ecc
RSA 证书
$ sudo ~/.acme.sh/acme.sh --installcert -d mydomain.me --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key
注意：无论什么情况，密钥(即上面的v2ray.key)都不能泄漏，如果你不幸泄漏了密钥，可以使用 acme.sh 将原证书吊销，再生成新的证书，吊销方法请自行参考 acme.sh 的手册
```
## 按这个教程生成证书 生成完证书后，把证书放到 home 目录下，v2board 生成的配置会去 /home 目录下找证书，所以必须放到这里。可以运行以下两条命令
```
cp /etc/v2ray/v2ray.crt /etc/v2ray/v2ray.key /home/
```
## 4. 启动 v2ray
```
service v2ray restart
```
## 5. 查看日志
```
tail -f /access.log /error.log
```
