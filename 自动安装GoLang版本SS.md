
> 本脚本采用的是[GoLang版本](https://github.com/shadowsocks/go-shadowsocks2/releases)，支持**AEAD加密方式**。

脚本短地址： [https://git.io/JzXAg](https://git.io/JzXAg)
脚本的使用介绍如下：
```bash
$ curl -L -o /usr/local/bin/ss2goctl https://git.io/JzXAg
$ chmod +/usr/local/bin/ss2goctl

$ ss2goctl 
Usage:
    ss2goctl server                        # 第一次安装服务端
    ss2goctl add                           # 服务端安装新服务
    ss2goctl uninstall                     # 卸载服务端安装的所有ss服务及相关软件
    ss2goctl uninstall [service]           # 卸载服务端安装的单个服务,service为服务名称

    ss2goctl status [service]              # 服务端使用：查看SS链接URI信息(默认service名为ssserver或ssclient)
    ss2goctl list                          # 查看SS服务名称列表信息
```

## 第一次安装ss2go
服务器安装命令：
```bash
ss2goctl server
```
根据提示，选择或者使用默认值都可以。

成功后，会提示客户端使用的SS链接地址。

> 警告：目前支持AEAD加密算法的客户端还不多，使用GoLang版本SS代理时可能会出现安卓/iOS移动端APP连不上问题。
> 
> 了解更多关于[AEAD加密方法](https://shadowsocks.org/en/wiki/AEAD-Ciphers.html)。
> 
