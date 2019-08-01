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

5.点击软件商店-PHP7.1后面的设置按钮，找到禁用函数这块，将含有proc开头的函数都删除掉，当然你也可以直接删除全部这些被禁用的函数

6.安装fileinfo拓展，并重启PHP

7.回到SSH软件中，进入到你的站点根目录，路径类似于  

`cd /www/wwwroot/你添加的站点域名`  

8.下载SSRPanel源码  

`git clone https://github.com/StriveMoring/SSRPanel.git`  

9.进入SSRPanel目录  

`cd SSRPanel`  

10.安装相关依赖  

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

20.在宝塔面板中新建数据库，数据库信息和19步骤保持一致

21.在宝塔面板文件-SSRPanel-sql目录下载生成的数据库，并上传导入进在20步创建的数据库

22.生成站点key  

`php artisan key:generate`  

PS：前端到此搭建完成，如果没有意外，您将看到登录界面
