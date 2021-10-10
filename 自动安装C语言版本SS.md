> 本脚本采用的是[C语言版本](https://github.com/shadowsocks/shadowsocks-libev)，不支持**AEAD加密方式**。
> 脚本支持大多数Linux系统发行版：CentOS/Ubuntu/Debian/Manjaro/ArchLinux等。

- 适用Linux系统： 大多数Linux系统发行版：CentOS/Ubuntu/Debian/Manjaro/ArchLinux等。
- 系统版本要求： 尽量选择比较新的发行版，比如CentOS8/Ubuntu20.04等，这些系统镜像大部分VPS都有的。脚本内部没做发行版的版本号判断。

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


## 查看一个SS服务信息

```bash
ssctl status servicename

# 查看所有服务信息
ssctl status
```

## 查看已经添加的服务列表
> 忘记自己添加的服务名称了？不要紧，使用`list`参数获取当前系统添加的服务名列表.

```bash
ssctl list
```

以上就是自动化安装脚本的全部内容，目前不支持**v2ray-plugin**配置，目前这样简单安装，脚本出错概率小，安装即用，操作下来几分钟就可以直接使用了。


---