# 安装说明（macOS / Apple Silicon）

> 本 app 未做苹果签名与公证，仅供小范围使用。安装时需要绕过一次 Gatekeeper，并在首次连接时输入一次管理员密码（用于安装网络代理 helper）。

## 1. 下载并放入「应用程序」

1. 从 GitHub Releases 下载 `clash-native-x.x.dmg`。
2. 双击打开 dmg，把 `clash-native` 拖到窗口里的「Applications」(`/Applications`)，然后推出（卸载）该磁盘镜像。

> 不要直接在挂载的 dmg 里运行 app —— 一定先拖进「应用程序」再运行。

## 2. 解除下载隔离（重要）

从网上下载的 app 会被系统标记隔离，直接双击会提示「已损坏 / 无法验证开发者」。打开「终端」执行一行命令即可解除：

```bash
xattr -dr com.apple.quarantine /Applications/clash-native.app
```

> `-r` 是递归，必须带上 —— 否则 app 内置的 mihomo 核心和 helper 仍处于隔离状态。

执行后正常双击打开即可。

> 备选方式：不想用终端的话，第一次双击被拦后，打开「系统设置 → 隐私与安全性」，下拉到底点「仍要打开」。

## 3. 首次连接

第一次点连接时，系统会弹出管理员密码框 —— 这是在安装网络代理特权 helper（写入 `/Library/PrivilegedHelperTools` 并注册 LaunchDaemon），输入密码授权一次即可，之后不再询问。

## 系统要求

- macOS（Apple Silicon，M 系列芯片）
- 暂不支持 Intel 芯片 Mac
