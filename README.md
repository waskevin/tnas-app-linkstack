# LinkStack for TerraMaster TOS

LinkStack  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

LinkStack 是一个自托管、可定制的个人链接主页和链接分享平台。

- 上游项目：https://linkstack.org/
- Docker 镜像：linkstackorg/linkstack:v4.8.8
- 项目仓库：https://github.com/waskevin/tnas-app-linkstack

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v4.8.8，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name linkstack --restart unless-stopped -e TZ=Asia/Shanghai linkstackorg/linkstack:v4.8.8
```

官方 Docker 镜像暴露 HTTP 80 和 HTTPS 443，并将站点数据挂载到 `/htdocs`；本 TOS 包映射宿主端口 10041/10441，并持久化 `/htdocs`。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 LinkStack 上游项目许可证为准。

## 相关链接

- 上游：https://linkstack.org/
- 镜像：https://hub.docker.com/r/linkstackorg/linkstack


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
