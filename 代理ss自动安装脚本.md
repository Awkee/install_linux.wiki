
## 自动安装C语言版本SS
> 本脚本采用的是[C语言版本](https://github.com/shadowsocks/shadowsocks-libev)，不支持**AEAD加密方式**。

脚本短地址： [https://git.io/install_ss_src.sh](https://git.io/install_ss_src.sh)
脚本的使用介绍如下：
```bash

$ curl -L -o /usr/local/bin/ssctl https://git.io/install_ss_src.sh
$ chmod +/usr/local/bin/ssctl

$ ssctl -h

Usage:
    ssctl server                        # 第一次安装服务端使用(主要安装服务相关软件、源码编译相关包以及防火墙初始化配置)
    ssctl add                           # 服务端安装新服务(多端口服务添加)
    ssctl uninstall                     # 卸载服务端安装的所有ss服务及相关软件
    ssctl uninstall [service]           # 卸载服务端安装的单个服务,service为服务名称

    ssctl status [service]              # 服务端使用：查看SS链接URI信息(默认service名为ssserver或ssclient)
    
    ssctl list                          # 查看SS服务名称列表信息
```

## 第一次安装操作
第一次安装ss服务端时，需要安装相关的依赖包、配置防火墙、开启BBR加速等操作。

执行命令也很简单：
```bash
ssctl server
```

## 添加多个SS服务操作
> 这个脚本支持添加多个SS代理服务，服务名保存在`$HOME/.ss.conf`文件内部。

```bash
ssctl add
```
根据提示，设置新端口、加密方式及服务名等信息，之后会自动添加服务和防火墙配置。

## 删除一个SS服务操作

当我们不想要某个SS服务了，可以通过下面命令来**删除**掉：
```bash
ssctl uninstall servicename
```
`servicename`是我们之前添加过的服务名。


