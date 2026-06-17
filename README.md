# clash-native

一个原生 macOS 的 mihomo（Clash）代理客户端 —— 用 SwiftUI 写的，界面跟随系统、支持菜单栏、订阅管理、策略组、规则、实时活动与连接监控。

> 仅分发编译好的应用，供小范围使用。本仓库**不含源码**。

## 下载

前往 [**Releases**](https://github.com/geenroooo/clash-native/releases/latest) 下载最新的 `clash-native-x.x.dmg`。

## 系统要求

- macOS（Apple Silicon，M 系列芯片）
- 暂不支持 Intel 芯片 Mac

## 安装

应用未做苹果签名与公证，首次需要解除一次下载隔离。完整步骤见 [INSTALL.md](INSTALL.md)，核心是这一行：

```bash
# 打开 dmg 把 clash-native 拖进「应用程序」后，终端执行：
xattr -dr com.apple.quarantine /Applications/clash-native.app
```

首次点连接时会要一次管理员密码（用于安装网络代理 helper），授权一次即可。

## 说明

- 本应用未签名、未公证，请自行判断是否使用。
- 运行时配置保存在 `~/Library/Application Support/ClashNative/`。
