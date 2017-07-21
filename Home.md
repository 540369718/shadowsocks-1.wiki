Welcome to the shadowsocks-1 wiki!
from https://github.com/sibylcloud/shadowsocks-1/wiki/%E8%AF%B4%E6%98%8E%E4%BB%A5%E5%8F%8A%E5%AE%89%E8%A3%85%E6%96%B9%E6%B3%95

# 说明

此程序为 ssshell 的替代品。
此程序基于 @breakwa11 的 Shadowsocks RSS 多用户版修改而来，在此表示感谢。
此程序实现了之前 ssshell 所具有所有特性。
此程序目前仅适配 魔改版。
特性

除多用户后端所具有的一般特性之外，配合魔改版 ss-panel ,此程序还具有以下特性。

自定义加密方式，混淆方式，混淆参数，协议以及协议参数（配合 RSS 客户端）。
节点在线IP上报。
节点分类，分组，总流量限制。
节点状态报告，负载以及 UPTIME 上报。
自动测试节点到三大运营商速度并且上报。
速度限制。
有IP离线列表，可以基于这个限制用户IP数。
可以设置禁止用户访问的IP以及端口。
云安全，可以上报本地封禁的IP。
可以自动封禁SS连接密码错误的IP。
可以接受自动化命令，方便批量管理服务器。
## 安装方法

参考 https://github.com/breakwa11/shadowsocks-rss/wiki/Server-Setup(manyuser) ，此处以 Ubuntu 为例。
```
    apt-get install vim 
    vim ~/.vimrc
        set fileencodings=utf-8,ucs-bom,gb18030,gbk,gb2312,cp936
        set termencoding=utf-8
        set encoding=utf-8
    source ~/.vimrc

    apt-get install build-essential
    wget https://github.com/jedisct1/libsodium/releases/download/1.0.11/libsodium-1.0.11.tar.gz
    tar xf libsodium-1.0.11.tar.gz && cd libsodium-1.0.11
    ./configure && make -j2 && make install
    echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf
    ldconfig

    apt-get install python-setuptools python-pip git
    pip install cymysql

    git clone -b manyuser https://github.com/glzjin/shadowsocks.git
    cd shadowsocks
    cp apiconfig.py userapiconfig.py
    cp config.json user-config.json
    vim userapiconfig.py
```
然后主要编辑 userapiconfig.py, 来解释下里面各项配置的意思
```
# Config
#节点ID 对应前端节点列表的ID
NODE_ID = 1

#自动化测速，为0不测试，此处以小时为单位，要和 ss-panel 设置的小时数一致
SPEEDTEST = 6

#云安全，自动上报与下载封禁IP，1为开启，0为关闭
CLOUDSAFE = 1

#自动封禁SS密码和加密方式错误的 IP，1为开启，0为关闭
ANTISSATTACK = 0

#是否接受上级下发的命令，如果你要用这个命令，请参考我之前写的东西，公钥放在目录下的 ssshell.asc
AUTOEXEC = 1

#是否以多线程模式运行，关闭这个限速就会无效。请优先测试 1 ，开启试试，能运行没。
MULTI_THREAD = 0

#多端口单用户设置，看重大更新说明。
MU_SUFFIX = 'zhaoj.in'
#多端口单用户设置，看重大更新说明。
MU_REGEX = '%5m%id.%suffix'

#不明觉厉
SERVER_PUB_ADDR = '127.0.0.1' # mujson_mgr need this to generate ssr link
#此处不要修改
API_INTERFACE = 'glzjinmod' #mudbjson, sspanelv2, sspanelv3, sspanelv3ssr, muapiv2(not support)
#mudb，不要管
MUDB_FILE = 'mudb.json'

# Mysql 数据库连接信息
MYSQL_HOST = '127.0.0.1'
MYSQL_PORT = 3306
MYSQL_USER = 'ss'
MYSQL_PASS = 'ss'
MYSQL_DB = 'shadowsocks'
MYSQL_UPDATE_TIME = 60

# 是否启用SSL连接，0为关，1为开
MYSQL_SSL_ENABLE = 0

# 客户端证书目录，请看 https://github.com/glzjin/shadowsocks/wiki/Mysql-SSL%E9%85%8D%E7%BD%AE
MYSQL_SSL_CERT = '/root/shadowsocks/client-cert.pem'
MYSQL_SSL_KEY = '/root/shadowsocks/client-key.pem'
MYSQL_SSL_CA = '/root/shadowsocks/ca.pem'

# API，不用管
API_HOST = '127.0.0.1'
API_PORT = 80
API_PATH = '/mu/v2/'
API_TOKEN = 'abcdef'
API_UPDATE_TIME = 60

# Manager 不用管
MANAGE_PASS = 'ss233333333'

#if you want manage in other server you should set this value to global ip
MANAGE_BIND_IP = '127.0.0.1'

#make sure this port is idle
MANAGE_PORT = 23333
```