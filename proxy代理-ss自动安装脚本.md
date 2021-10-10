
## proxy/install_ss_src.sh自动安装C语言版本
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

### 第一次安装
第一次安装ss服务端时，需要安装相关的依赖包、配置防火墙、开启BBR加速等操作。

执行命令也很简单：
```bash
ssctl server
```



## proxy/install_ss.sh自动安装GoLang版本
> 本脚本采用的是[GoLang版本](https://github.com/shadowsocks/go-shadowsocks2/releases)，支持**AEAD加密方式**。

脚本短地址： [https://git.io/JzXAg](https://git.io/JzXAg)
脚本的使用介绍如下：
```bash
$ ./install_ss.sh -h

Usage:
    install_ss.sh server                        # 第一次安装服务端
    install_ss.sh uninstall                     # 卸载服务端安装软件及配置，默认端口12345
    install_ss.sh uninstall  port               # 卸载服务端安装软件及配置，自定义端口port

    install_ss.sh client uri  port              # 第一次安装客户端
    install_ss.sh uninstall  client             # 卸载客户端安装软件及配置

    install_ss.sh enable_bbr                    # 启用BBR加速(服务端第一次安装自动开启)

```

服务器安装命令：
```
curl -o install_ss.sh https://git.io/JzXAg
sh ./install_ss.sh server
```
根据提示，选择或者使用默认值都可以。

成功后，会提示客户端使用的SS链接地址。

> 警告：目前支持AEAD加密算法的客户端还不多，使用GoLang版本SS代理时可能会出现安卓/iOS移动端APP连不上问题。
> 
> 了解更多关于[AEAD加密方法](https://shadowsocks.org/en/wiki/AEAD-Ciphers.html)。
> 
