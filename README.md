# ZCode-Offline

ZCode Windows x64 与 Linux x64 SSH 远程开发离线资源的个人维护仓库。每个稳定版独立发布，保留历史版本。

**[下载最新版本（Releases）](https://github.com/kokokov/ZCode-Offline/releases/latest)** · **[Docker 容器 SSH 安装教程](docs/docker-ssh-server.md)**

## 每版资源

- Windows x64 官方安装包（EXE）
- Linux x64 官方 SSH runtime（tar.gz）及同版 source-server-release.json
- 远程开发离线 ZIP，包含 Linux 资源、本机 CDN 工具、源码、启动脚本、使用教程和校验文件
- Docker OpenSSH 安装教程及官方许可、NOTICE 与 SHA256SUMS.txt

## 离线连接 Windows → Linux

1. 下载同版本 Windows 安装程序与远程离线 ZIP，通过获准渠道转移到离线电脑并解压 ZIP。
2. 双击 start-cdn.cmd，保持窗口运行。
3. PowerShell 执行用户级配置：

~~~powershell
[Environment]::SetEnvironmentVariable('ZCODE_REMOTE_ASSET_CDN_BASE_URL','http://127.0.0.1:8765/zcode/electron/releases','User')
~~~

4. 完全退出并重启 ZCode；新建 SSH 连接，在高级选项选择「本地下载后上传」。按 ZIP 内 README 检查版本和 HTTP 文件路径。
5. 停止服务可按 Ctrl+C；不再需要本地 CDN 时清除用户级环境变量并重启 ZCode。

参考 [jayxuz/zcode_remote_offline](https://github.com/jayxuz/zcode_remote_offline) 的离线方案以及 [官方远程开发文档](https://zcode.z.ai/cn/docs/remote-development)。本地工具独立实现，仅监听 127.0.0.1。官方安装资源未经修改，按其随附许可分发；非官方发布渠道。离线仅指安装资源，模型服务仍需通过批准的网络可达；实际 Windows 和公司服务器连接尚需验证。
