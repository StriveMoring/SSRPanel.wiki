Welcome to the SSRPanel wiki!

# 使用宝塔面板搭建SSRPanel

## 一、安装前注意事项
SSH连接服务器之后如果不是Root权限，使用以下命令切换：  

`sudo -i`

## 二、SSRPanel前端的搭建
1.安装宝塔面板：  

`yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh`  

2.登录宝塔面板安装LNMP环境，PHP版本要选择7.1，其他组件就默认即可。  

PS：如果搭建了宝塔面板忘记了后台地址、用户名和密码输入以下命令就可以显示入口了  

`bt default`

3.环境安装好后，新建一个网站

4.输入你的站点域名，其他默认，点击提交

5.点击软件商店-PHP7.1后面的设置按钮，找到禁用函数这块，将含有proc开头的函数和putenv函数都删除掉，当然你也可以直接删除全部这些被禁用的函数

6.安装fileinfo拓展，并重启PHP

7.回到SSH软件中，进入到你的站点根目录，路径类似于  

`cd /www/wwwroot/你添加的站点域名`  

8.下载SSRPanel源码  

`git clone https://github.com/StriveMoring/SSRPanel.git`  

9.进入SSRPanel目录  

`cd SSRPanel`  

10.安装相关依赖  

`php composer.phar update`  
`php composer.phar install`  

11.安装第三方YUM源  

`rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`  
`rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm`  

12.安装扩展  

`yum install \
php71w-bcmath \
php71w-zip \
php71w-curl \
php71w-gd2 \
php71w-fileinfo \
php71w-mbstring \
php71w-openssl \
php71w-tokenizer \
php71w-ctype \
php71w-pdo \
php71w-json \
php71w-xml \`  

13.拷贝一份env文件  

`cp .env.example .env`  

14.创建目录（可选，如果不打此行代码报错，则从此往下打一遍）  

`mkdir -p storage/framework/views`  
`mkdir -p storage/framework/cache`  
`mkdir -p storage/framework/sessions`  

15.将storage目录设为www用户组  

`chown -R www:www storage/`  

16.给storage目录设置777权限  

`chmod -R 777 storage/`  

17.回到宝塔面板中，点击你的网站设置，找到伪静态，设置为laravel5规则，并保存

18.网站目录设置为SSRPanel，保存，运行目录设置为/public，保存

19.在SSH中输入以下命令，按i键更改DB_USERNAME、DB_PASSWORD，按esc键，输入:wq保存退出  

`vi .env`  

20.在宝塔面板中新建数据库，数据库信息和19步骤保持一致，编码选择utf8mb4

21.在宝塔面板文件-SSRPanel-sql目录下载生成的数据库，并上传导入进在20步创建的数据库

22.找到站点根目录下的config目录，编辑目录内的database.php文件，修改对应的MySQL信息为你自己的

23.生成站点key  

`php artisan key:generate`  

PS：前端到此搭建完成，如果没有意外，您将看到登录界面（默认用户名：admin,密码：123456）

# 三、SSRPanel后端的搭建
1.进入到root目录下  

`cd /root`  

2.安装libsodium，让后端支持更多的加密方式  

`yum -y groupinstall "Development Tools"`  
`wget https://github.com/jedisct1/libsodium/releases/download/1.0.10/libsodium-1.0.10.tar.gz`  
`tar xf libsodium-1.0.10.tar.gz && cd libsodium-1.0.10`  
`./configure && make -j2 && make install`  
`echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf`  
`ldconfig`  

3.再次回到root目录下  

`cd /root`  

4.下载后端程序  

`git clone -b manyuser https://github.com/StriveMoring/shadowsocksr.git`  

5.进入到shadowsocksr目录  

`cd shadowsocksr`  

6.安装依赖  

`./setup_cymysql.sh`  

7.初始化配置文件  

`./initcfg.sh`  

8.修改userapiconfig.py的接口为glzjinmod  

`vi userapiconfig.py`  

9.修改user-config.json，将connect_verbose_info的值改为1。（另外根据自己的需要修改相关的加密方式、混淆、协议等等，可选）  

`vi user-config.json`  

10.修改usermysql.json，将数据库信息改为你自己的，另外记得修改node_id的值为1  

`vi usermysql.json`

11.测试运行一下后端，看看是否正常（不报错，就正常）  

`python server.py`  

12.按键盘组合键Ctrl+C退出，然后将后端放到后台运行  

`./run.sh`  

13.关闭CentOS的防火墙  

`service iptables stop`（centos6）  
`systemctl stop firewalld.service`(centos7)  

14.禁止开机启动  

`systemctl disable firewalld.service`(centos7)  

15.回到ssrpanel的后台中去，点击节点管理，新增一个节点，在新页面填写我们刚才后端节点的配置信息

PS：至此就大功告成了，关于SSRPanel如何使用的wiki，[请点击这里](https://github.com/StriveMoring/SSRPanel-wiki)

# 四、Tips：邮箱的设置
1.在SSH里进入SSRPanel根目录  

`cd /www/wwwroot/你的域名/SSRPanel`  

2.编辑.env文件里面的MAIL开头的相关必要设置  

`vi .env`  

3.从V4.7.2开始邮件全部走队列处理，所以必须在面板根目录下执行一次以下命令，而且每次重启系统后都需要执行，否则发不出邮件  

`sh queue.sh`  

PS：发邮件失败处理：出现 Connection could not be established with host smtp.exmail.qq.com [Connection timed out #110] 这样的错误  

`因为smtp发邮件必须用到 25,26,465,587,993,994,995 这七个端口，故需要允许这七个端口通信`
`如果发送邮件无法成功，请注意php里面fileinfo是否安装，部分函数禁用是否删除（全部删除也没关系）`

# 五、Tips：bbr加速的安装（不支持OPENVZ）
`yum -y install wget`

`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh`

`chmod +x bbr.sh`

`./bbr.sh`

`【注意：】输入命令lsmod | grep bbr 如果出现tcp_bbr字样表示bbr已安装并启动成功`

`【注意2：】如果创建的是centos7的服务器，安装bbr加速后需要使用命令关闭防火墙，否则无法使用代理。CentOS 7.0默认使用的是firewall作为防火墙。`

查看防火墙状态命令：`firewall-cmd --state`

停止firewall命令：`systemctl stop firewalld.service`

禁止firewall开机启动命令：`systemctl disable firewalld.service`

# 六、tips: 定时任务不执行

不用宝塔自带的计划任务，因为宝塔自带的计划任务无法以www:www身份去执行任务，会导致面板无法正常写入日志
在vps中输入：

`crontab -e -uwww`

然后贴上 

`* * * * * php /www/wwwroot/ssrpanel/artisan schedule:run >> /dev/null 2>&1`

(假设你ssrpanel位于/www/wwwroot下)

重点来了，宝塔默认创建的 www 用户是没有运行目录的，所以必须给 www 用户创建一个目录，否则没法用其身份去运行crontab，执行该命令即可：

`mkdir /home/www && chown -R www:www /home/www/`

# 七、tips：数据库无法启动
在宝塔面板里无论怎么点数据库重启都无法启动数据库（mysql），无论加大swap还是扩大vps内存都无效
问题出在权限上，执行该命令即可：

`chown -R mysql:mysql /www/server/data/ && chown -R root:mysql /www/server/mysql/ && chown -R www:www /www/wwwroot/*.*`