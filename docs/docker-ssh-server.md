# 内网编译服务器 Docker 容器 OpenSSH 安装教程

适用结构：Windows ZCode → 获准内网宿主机端口 → Ubuntu 22.04 x86_64 容器 sshd → ZCode Linux SSH runtime。示例地址、用户名、项目目录均需按管理员批准的实际环境替换。本文未在具体公司服务器验证。

## 1. 检查环境

在宿主机和容器中分别执行：

~~~bash
uname -m
uname -r
getconf GNU_LIBC_VERSION
cat /etc/os-release
~~~

容器共享宿主机内核，只带来较新的用户空间和 glibc。ZCode 支持 Ubuntu 20.04 及以上；其他 Linux 要求 glibc ≥ 2.28、内核 ≥ 4.18。Ubuntu 18.04 和 CentOS 7 原生环境不在支持范围。注意 OpenSSH 的 sshd 与 ZCode 安装的 SSH runtime 是两个服务。

## 2. 离线准备 SSH 镜像

在获准联网的环境构建匹配架构和基础镜像。已有编译镜像时，应从批准的编译镜像派生，不要丢失原有工具链、用户 UID/GID 和配置。最小 Ubuntu 22.04 示例 Dockerfile：

~~~dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y --no-install-recommends openssh-server ca-certificates curl tar gzip coreutils && rm -rf /var/lib/apt/lists/* && rm -f /etc/ssh/ssh_host_* && useradd -m -s /bin/bash developer && mkdir -p /run/sshd /home/developer/.ssh && chown developer:developer /home/developer/.ssh && chmod 700 /home/developer/.ssh
RUN printf '%s\n' 'PermitRootLogin no' 'PasswordAuthentication no' 'KbdInteractiveAuthentication no' 'PubkeyAuthentication yes' 'AllowUsers developer' > /etc/ssh/sshd_config.d/00-local.conf
EXPOSE 22
CMD ["/bin/sh", "-c", "mkdir -p /run/sshd && ssh-keygen -A && /usr/sbin/sshd -t && exec /usr/sbin/sshd -D -e"]
~~~

~~~bash
docker build --platform linux/amd64 -t zcode-ssh:ubuntu22.04 .
docker save zcode-ssh:ubuntu22.04 | gzip > zcode-ssh-ubuntu22.04-amd64.tar.gz
sha256sum zcode-ssh-ubuntu22.04-amd64.tar.gz > image.sha256
~~~

通过公司允许的导入渠道将文件传入内网。内网宿主机上校验然后导入：

~~~bash
sha256sum -c image.sha256
gzip -dc zcode-ssh-ubuntu22.04-amd64.tar.gz | docker load
~~~

有批准的内网 APT 镜像时，也可在匹配版本的容器内执行 apt-get update 和 apt-get install openssh-server 等依赖。完全离线时优先导入完整镜像，不要只下载单个 deb 忽略依赖。

## 3. 运行容器和配置密钥

Windows PowerShell 使用已有密钥或运行 ssh-keygen -t ed25519，切勿覆盖旧密钥；仅将 .pub 公钥传到宿主机，私钥留在 Windows。

宿主机命令（实际地址替换 BIND_IP；只挂载获准目录，示例只读；确认端口 2222 未占用）：

~~~bash
BIND_IP=192.0.2.10
PROJECT_DIR=/path/to/approved/project
docker run -d --name zcode-ssh-dev --restart unless-stopped -p "${BIND_IP}:2222:22" -v "${PROJECT_DIR}:/workspace:ro" zcode-ssh:ubuntu22.04
docker cp ./developer.pub zcode-ssh-dev:/home/developer/.ssh/authorized_keys
docker exec -u root zcode-ssh-dev sh -c 'chown developer:developer /home/developer/.ssh/authorized_keys && chmod 600 /home/developer/.ssh/authorized_keys'
docker port zcode-ssh-dev 22
docker logs --tail 30 zcode-ssh-dev
docker exec zcode-ssh-dev ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

通过可信渠道核对主机指纹，仅允许授权来源访问映射端口。禁止开放公网、root 密码登录或特权容器。已有容器先用 docker inspect 检查挂载与端口；现有容器不能直接增加 -p。若已映射，可在经批准的容器内安装 sshd、配置用户公钥，运行 sshd -t 检查后启动 /usr/sbin/sshd；持久化启动应使用原镜像的入口点或进程管理方案。否则新建测试容器并保留旧容器，不能直接删除生产容器。重建前按审批保存必要用户目录、配置、主机密钥和项目目录。

## 4. Windows 验证

~~~powershell
Test-NetConnection HOST -Port 2222
ssh -p 2222 -i "$HOME\.ssh\id_ed25519" developer@HOST
sftp -P 2222 developer@HOST
~~~

HOST 为获准内网地址。登录后检查 id、uname -m、uname -r、getconf GNU_LIBC_VERSION、ls -ld /workspace。确认目录与普通用户权限匹配；需要写入时使用批准的可写挂载，勿 chmod 777。

## 5. ZCode 离线连接

从 Releases 下载同版客户端和远程离线 ZIP。解压 ZIP 并启动本地 CDN；设置 ZCODE_REMOTE_ASSET_CDN_BASE_URL 为 http://127.0.0.1:8765/zcode/electron/releases，然后完全退出重启 ZCode。设置 → 远程设备 → 新建 SSH 连接，主机填宿主机内网地址、端口 2222、developer、私钥；高级选项资源下载选「本地下载后上传」。连接后再添加容器项目路径。模型服务仍须可达获准地址；挂载源码不会带来宿主机的编译工具链。

## 6. 常见错误和回滚

- Timeout：查 docker port、容器状态和获准 ACL，不要直接关防火墙。
- Permission denied (publickey)：查用户名、公钥权限、日志和指纹。
- SSH 成功而 ZCode 失败：查 SFTP、版本清单、本地 CDN、容器架构/glibc/内核以及用户目录权限。
- 回滚时只停止新建的测试容器（docker stop zcode-ssh-dev），保留旧容器、挂载数据和配置；不要删除原数据。

参考：[ZCode 远程开发](https://zcode.z.ai/cn/docs/remote-development) · [Docker 端口映射](https://docs.docker.com/engine/network/port-publishing/) · [Docker 镜像导出](https://docs.docker.com/reference/cli/docker/image/save/) · [Ubuntu OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)。
