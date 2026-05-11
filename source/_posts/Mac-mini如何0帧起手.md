---
title: Mac mini如何0帧起手
date: 2026-05-08 22:18:23
tags:
---

几个月前，本人也是新入手了一台Mac mini, 然后开始着手配置mac上面的一些基础设施想着以后去把他作为一个家用的服务器。

那么一起来看看吧。

## 0 连接世界

### Quick Start

首先第一步肯定是配置魔法上网，我最常用的方案是v2rayA配合自己订阅的vpn节点.

你需要先给自己安装xcode（在应用商店里），然后打开终端:

```zsh
xcode-select --install
sudo xcodebuild -license
```

执行上述命令来安装Command Line Tools，你将看到弹出的提示，然后选择是，并按回车.

执行完毕后，使用国内镜像来安装homebrew:

```zsh
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```

然后跟据提示选择阿里云（推荐的源），然后按照提示source一下环境变量所在的profile就可以用`brew --version`查看安装效果.

然后运行下列命令安装并启动v2raya：

```zsh
brew install v2raya/v2raya/v2raya
brew services start v2raya/v2raya/v2raya
```

然后去localhost对应端口访问v2raya: [http://localhost:2017](http://localhost:2017)

导入订阅，然后随便在终端里ping一个外网网址，能ping通就ok了，至此，序章完成.

### 一些其他的方案(clash verge, flclash)

由于煮啵希望可以尽可能多的尝试一些之前没有taste过的代理工具，所以这边会再介绍两种同学推荐的，并且从理论的角度去介绍一些挂代理的时候可选的网络配置.

## 1 趁手的工具

### 优雅的终端 -- iTerm2

![](https://cdn.jsdelivr.net/gh/Alpaca10086zyys/BlogImage/20260509154331.png)

非常趁手好用的终端工具，可以做一些配置来让他更符合你自己的使用习惯：[下载](https://iterm2.com/downloads.html)

一个待填的坑：[你的iTerm2和我的iTerm2好像不一样：写给不爱看官方doc的宝宝]()

### 截图工具 -- snipaste



### 分屏工具 -- rectangle

### 可爱的输入法 （不是）

## 2 符合Geek宝宝体质的环境

### 强大的包管理器 -- Homebrew

这个在QuickStart里面已经有提到了安装方法.

### Node版本管理 -- NVM？ Volta！

#### 你曾经使用nvm

用brew安装：

```zsh
brew install nvm
```

安装后添加到环境变量：

```zsh
mkdir ~/.nvm
vi ~/.zshrc # 加入一行：export NVM_DIR="$HOME/.nvm"
source ~/.zshrc
```

#### 然而volta将让你忘记nvm的指令


## 参考文献
> [macOS下安装Xcode Command Line Tools的详细指南-百度开发者中心](https://developer.baidu.com/article/details/2883554)
> [快速上手 - v2rayA](https://v2raya.org/docs/prologue/quick-start/)
