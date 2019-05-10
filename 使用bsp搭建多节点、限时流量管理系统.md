使用bsp搭建多节点、限时流量管理系统

有时候我们需要架构一种模式，就是一个ss用户(即一个端口)，可以在我们架设好的多个vps节点上使用ss，而且能够将用户在各个节点的流量进行统计管理，并对用户使用时间进行限制。下面讲下如何用bsp的web分支去实现这一架构。 我们首先需要一台管理服务器，他负责接收各个节点推送过来的用户流量使用情况，并进行统计管理。

1.部署管理服务器（不一定要是境外主机）

管理服务器需要的环境为appache+mysql+php，这里直接用Teddysun的lamp一键安装包

git clone https://github.com/teddysun/lamp.git
cd lamp
chmod +x *.sh
./lamp.sh
执行上述命令，默认回车就行，可以设置下数据库密码，接下来会用到，留空也行。安装过程有点慢，等安装完成，出现如下提示：

Start time     : 2017-11-18 22:39:15
Completion time: 2017-11-18 22:59:29 (Use: 20 minutes)
Welcome to visit our website: https://lamp.sh
Enjoy it
浏览器访问服务器ip，如出现带"Congratulations. LAMP is installed successfully!"字样的页面则说明环境已经搭建完了，接下来来安装bsp管理端的api，分步执行如下命令，双斜杠后面是注释，不要复制。

cd /data/www/default 　//切换到网站根目录
git clone -b web https://github.com/edboffical/bsp.git //clone bsp　web分支
cd bsp/api-m //切换到管理服务器api文件夹
我们要对api-m目录下的config.php文件进行配置，请按照各自情况填写，内容如下（双斜杠后面是注释，不要复制，在config.php原有内容上修改即可）：

<?php
return [
    'db_user' => 'root',       //数据库用户名，默认为root
    'db_pwd'  => 'mm123456',   //数据库密码，如果没有设置就为空
    'bsp_key' => '4j9i03mm92js83'　//bsp key，自己定义，数字加英文字符串即可，后面用于权限验证
]
?>
配置完成之后，我们浏览器访问:服务器ip/bsp/api-m/index.php，如出现带"bsp api is installed successfully!"字样的页面则说明部署管理服务器端api已经搭建完了。

success

2.节点服务器的搭建

首先我们需要一台vps，然后在上面搭建ss，并配置多用户，这些我都不讲了，有不会的可以看以前我在csdn上发的这篇文章

我就讲下怎么搭建节点端的api，我们在节点端安装完ss并配置完之后，我们同样需要为节点服务器安装lamp环境，过程和步骤同上，安装完成之后我们再来安装bsp web分支

cd /data/www/default 　//切换到网站根目录
git clone -b web https://github.com/edboffical/bsp.git   //clone bsp　web分支
cd bsp
chmod 775 install
./install
然后我们需要配置下bsp目录下api-n目录里的两个php文件，保证这两个php文件里bsp_key的值和管理服务器搭建时定义的bsp key相同

接着我们需要配置两个文件，一个是bsp配置文件路径为：/etc/byte/byte_ss.json，配置内容如下，按照各自情况填写：

{
    "ssconf_path":"/etc/shadowsocks-python/config.json",   ----shadowsocks多用户配置文件路径
    "ress_cmd":"/etc/init.d/shadowsocks-python restart",   ----shadowsocks重启命令
    "limit_method":"web",                                  ----bsp运行模式，这里选用web
    "get_traffic_url":"管理服务器ip/bsp/api-m/gt.php",  ----bsp获取流量地址
    "mod_traffic_url":"管理服务器ip/bsp/api-m/ut.php",  ----bsp上传流量地址
    "bsp_key":"4j9i03mm92js83",    ---bsp key，需与管理服务器api中config.php中定义的一样
    "update_time":"60",            ---bsp流量使用情况更新时间（ss重启/端口生效时间），单位s
    "port_limit": {                ----端口limit表
    }
}
还有一个配置文件是/etc/sudoers，我们需要给appache管理员运行权限

这个文件不能直接修改，我们需要用命令visudo进入，然后在里面添加两句：

appache ALL=(ALL:ALL) ALL
%apache ALL=(ALL) NOPASSWD:ALL
之后我们按ctrl+o保存，回车，然后再ctrl+x退出，即可。

我们可以cat /etc/sudoers查看一下，有以上两句即可。

接下来我们需要把这个配置文件:php.ini上传至节点服务器的/usr/local/php/etc/目录下

然后我们用/etc/init.d/httpd restart重启下apache

到这里我们的api就全部部署完了，接下来讲下如何通过api增加节点，增加用户等...

3.bsp api的使用

部署并配置好节点服务器后，我们需要向管理服务器数据库添加这个节点服务器的信息。

请求的api地址为：管理服务器ip/bsp/api-m/bsp.php

请求类型为post 返回数据格式为json

参数如下：

operation参数为指定操作方法，有如下值：au(增加用户)、mu(修改用户数据)、as(增加节点)

lu(获取指定用户信息)、du(删除指定用户)、ls(列出节点服务器列表)、ds(删除制定id节点服务器)

还有一般情况不用的：gt(获取用户已用流量)、ut(上传用户流量)
每个操作方法都有自己特定的参数，比如当operation值为au(增加用户)时，在构造post数据时还需要如下参数：

port(端口，如1214)、pwd(密码如123456)、total(分配流量总额，如1000，即1000M)、due_time(用户到期时间戳，如1511024650)和key
这里说下参数key，每一个post请求都有一个key，key的值为bsp key(管理服务器config.php中的配置值)+各个参数的值，再进行MD5加密

注意：bsp key后面加各个参数的值一定要按照顺序！按我下面列出的顺序

比如这里的key的值即为:

4j9i03mm92js83+port+pwd+total+du_time即字符串4j9i03mm92js83121412345610001511024650，再对该字符串进行MD5加密，即key的值为d3e7d8dd16d03bbb3efdc829cf9e4e10
出于安全考虑，每个请求都有一个特定的key，根据之前配置的bsp key和请求参数来生成。

然后列下每个操作要跟的参数（出现新参数名我就解释下）：

1.mu：port、pwd、used(已用流量)、total、due_time、key 这里除了port和key必填，其他参数需要修改就填，比如需要修改用户密码则提交pwd参数，否则留空，下面没有特殊说明都为必填
2.as:ip(节点服务器ip)、key
3.lu:port、key
4.du:port、key
5.ls:key
6.ds:id(节点服务器id，通过ls可以查看)、key
7.gt:port、key
8.ut:port、t(用掉流量)、key

接下来我们向管理服务器提交新部署好的节点服务器信息，例如我这里的管理服务器ip为45.32.32.231，节点服务器ip为198.13.43.126

则我们向http://45.32.32.231/bsp/api-m/bsp.php 提交post数据

参数如下：

operation=as
ip=198.13.43.126
key=b81356a54fa038d61d91ea71b7f3709a //md5(bsp key+ip)
因为postman莫名奇妙抽风了，就直接用控制台测试提交post数据，如下图：

1

提交成功之后返回json数据 显示success

2

接着我们可以用ls(列出节点服务器列表)操作验证下是否成功入库，提交如下数据后返回如下

3

可以看到返回success，并列出了节点服务器

我们再接着用au(增加用户)添加一个ss上网用户，提交如下数据后返回如下

4

返回success，这时如果前面的配置没错，那么管理服务器会自动向节点服务器发送添加用户请求

我们可以查看下节点服务器的/etc/byte/ss_byte.json配置文件

5

可以看到8989端口的信息已经同步添加到了节点服务器

现在我们在节点服务器上输入bsp --start开始运行bsp

然后测试下账户是否能够正常使用ss 连上ss刷了下ins后用gt(获取用户已用流量)

6

可以看见 返回8 说明已用8m

以后部署新节点和上面的方法一样 其他的操作方法请自行测试

注意：推荐在新节点添加之后创建一个不会过期的用户以保证bsp一直运行 因为当所有用户都过期bsp检测到监测列表为空时就会自动退出运行

另：有时候bsp可能会因为某些不可预知的因素停止运行，导致用户流量不更新，出现这种情况只要在节点服务器执行bsp --start重新运行即可，停止运行期间没有更新的用户流量就会自行上传