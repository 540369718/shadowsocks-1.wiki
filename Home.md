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
    
```
