### # 编辑源
### # 使用清华大学 TUNA 镜像源 打开网址将内容复制到gitlab-ce.repo文件中，编辑路径vim /etc/yum.repos.d/gitlab-ce.repo
[gitlab-ce]
name=Gitlab CE Repository
baseurl=https://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/yum/el$releasever/
gpgcheck=0
enabled=1

### # 更新本地 YUM 缓存
sudo yum makecache

### # 安装 GitLab 社区版
sudo yum install gitlab-ce #(自动安装最新版)
sudo yum install gitlab-ce-8.8.4-ce.0.el6 #(安装指定版本)

### # 保存修改后，使用vagrant reload 重新启动虚拟机。
### # 因为gitlab要求的内存分配不能小于2048M，否则会报 502 Whoops, GitLab is taking too much time to respond.  

### # 配置gitlab使用本机lnmp的nginx
### 编辑gitlab配置文件，debian中默认位于在/etc/gitlab/gitlab.rb：
修改external_url = 'http://gitlab.vgt.com' // nginx 中配置的站点域名
添加nginx['enable'] = false //禁用内置nginx
web_server['external_users']前的注释并设置值为['www'] //我本地环境为lnmp，所以填写为www
gitlab_workhorse['listen_network'] = "tcp"
gitlab_workhorse['listen_addr'] = "127.0.0.1:8090"//此处ip与端口在nginx中要用到（这点尤为重要，与gitlab.conf的proxy_pass要一至）
### 添加git_data_dirs({ "default" => { "path" => "/home/gitlab/git-data" } }) //修改gitlab默认的文件存储位置，gitlab默认的位置是：/var/opt/gitlab/git-data
### 以上修改后要执行
gitlab-ctl reconfigure

### nginx配置
### 从gitlab官方下载nginx配置文档到/usr/local/nginx/conf/vhost/目录下
### 网址：https://gitlab.com/gitlab-org/gitlab-recipes/tree/master/web-server/nginx 
### 在/usr/local/nginx/conf/vhost/目录下创建gitlab.conf文件，把从gitlab官网获取到的conf文件的内容粘贴进去，并做如下修改：
1、listen 0.0.0.0:80 default_server;视情况去掉default_server
2、server_name:gitlab.vgt.com
3、proxy_pass http://gitlab-workhorse; 修改为gitlab.rb文件中配置的listen_addr的值proxy_pass http://127.0.0.1:8090
4、access_log  /var/log/nginx/gitlab_access.log;error_log   /var/log/nginx/gitlab_error.log;//需要手动创建log文件

### 重启后并不能访问成功，需要开放8090端口，我直接开放了8080:8099端口
vi /etc/iptables.ruls
添加
 -A INPUT -p tcp -m tcp --dport 8080:8099 -j ACCEPT
保存退出后，使用iptables-restore /etc/iptables 把规则导入至iptables中，并让他生效。
注：想让iptables添加的规则在服务器重启后也生效的方法是：
vi /etc/network/if-pre-up.d/iptables
添加：iptables-restore < /etc/iptables.rules
到此已经配置完了，
输入以下命令已确认所有所需服务及配置以正确启动或加载
lnmp nginx restart
gitlab-ctl stop
gitlab-ctl reconfigure
gitlab-ctl start
本机为windows10，host文件增加：
#gitlab.vgt.com start
192.168.5.112  	gitlab.vgt.com
#gitlab.vgt.com end
在浏览器里输入：gitlab.vgt.com，出现了熟悉的界面。
（至此已经安装配置好了两台服务器，一台局域网的，一台阿里云的，不过都是debian8。本文使用的是gitlab-ce，gitlab-ee也适用，因为刚开始没注意直接从官网复制命令安装了ee版）

### 注意事项
gitlab.rb配置文件中的lister_addr要与nginx.conf中的proxy_pass保持一致，除了http://
gitlab.rb配置文件中的external_url要与nginx.conf中的server_name保持一致，除了http://
gitlab.rb配置文件中的external_users要与nginx用户保持一致，debian中默认为www-data,lnmp默认为www,centos默认为nginx
配置iptables开放相应端口

原文章出处：https://jingyan.baidu.com/article/f25ef254a773bb482c1b82fa.html
参考文章：https://www.linuxidc.com/Linux/2017-12/149766.htm