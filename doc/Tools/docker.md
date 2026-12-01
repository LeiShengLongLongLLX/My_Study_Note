# Docker 容器化开发学习笔记

根据你采用的框架，以下是完整的 Docker 学习笔记。

## 一、概要介绍与环境搭建

### 1.1 Docker 概要介绍

#### 1.1.1 Docker 是什么

Docker 是一个开源的**容器化平台**，用于开发、发布和运行应用程序。它通过将应用及其依赖打包到轻量级、可移植的**容器**中，实现"一次构建，到处运行"。

#### 1.1.2 核心价值

- **环境一致性**：消除"在我机器上能跑"的问题，开发、测试、生产环境完全一致
- **快速交付**：秒级启动，加速开发迭代和部署流程
- **资源高效**：相比虚拟机，容器共享宿主机内核，占用资源少
- **易于编排**：配合 Docker Compose、Kubernetes 实现复杂应用的自动化管理

#### 1.1.3 核心概念

| 概念 | 说明 |
|------|------|
| **镜像（Image）** | 只读模板，包含应用及运行环境 |
| **容器（Container）** | 镜像的运行实例，可启动、停止、删除 |
| **仓库（Registry）** | 存储和分发镜像的服务，如 Docker Hub |
| **Dockerfile** | 定义如何构建镜像的文本文件 |
| **Compose** | 定义和运行多容器应用的工具 |

#### 1.1.4 架构概览

Docker 采用 **客户端-服务端（C/S）架构**：

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Docker CLI │ ───→ │  dockerd     │ ───→ │ containerd  │
│  (客户端)    │      │  (守护进程)   │      │  (运行时)    │
└─────────────┘      └──────────────┘      └─────────────┘
                            │
                     ┌──────┴──────┐
                     │   镜像/容器  │
                     │   网络/卷    │
                     └─────────────┘
```

- **Docker Client**：用户通过 `docker` 命令与守护进程通信
- **Docker Daemon（dockerd）**：管理镜像、容器、网络、卷
- **containerd / runc**：底层容器运行时，负责实际创建和运行容器

#### 1.1.5 技术基础

Docker 依赖 Linux 内核三大特性：
- **Namespace**：资源隔离（进程、网络、挂载点等）
- **Cgroups**：资源限制（CPU、内存、I/O）
- **UnionFS**：分层文件系统，实现镜像的共享与复用

#### 1.1.6 适用场景

- 微服务架构部署
- CI/CD 流水线
- 开发环境统一
- 快速搭建测试环境
- 边缘计算、Serverless

#### 1.1.7 发展简史

- 2013 年，dotCloud 公司开源 Docker，迅速成为容器事实标准
- 2015 年，OCI（Open Container Initiative）成立，制定容器标准
- 2017 年后，Kubernetes 成为容器编排事实标准，Docker 从运行时转向开发者工具
- 2024 年起，Docker 推出 **Docker Hardened Images**，强化基础镜像安全

---

### 1.2 安装（Win/Mac/Linux）

**Docker Desktop**（Windows / macOS）是面向桌面操作系统的易安装应用，包含 Docker 守护进程、Docker 客户端、Docker Compose、Kubernetes 等组件。下载安装包后按向导完成安装即可。

**Docker Engine**（Linux）通过官方仓库安装：

```bash
# Ubuntu 示例
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

### 1.3 镜像加速

国内环境建议配置镜像加速器，编辑 `/etc/docker/daemon.json`：

```json
{
  "registry-mirrors": ["https://your-mirror.com"]
}
```

重启 Docker 使配置生效：`sudo systemctl restart docker`

### 1.4 验证与卸载

```bash
# 验证安装
docker version
docker run hello-world
```

**macOS 卸载**：Docker Desktop 将容器和镜像存储在 Mac 文件系统的一个磁盘镜像文件中（如 `Docker.raw`），位置可在设置中查看。卸载前建议先清理不需要的容器和镜像。

---

## 二、容器（Container）

### 2.1 概念与本质

容器是镜像的运行时实例。镜像与容器的关系类似于面向对象编程中的**类与实例**——镜像是静态定义，容器是镜像运行时的实体。容器是一个轻量级、可移植的独立运行环境，包含应用运行所需的一切，不依赖宿主机上已安装的内容。

### 2.2 容器 vs 虚拟机

| 维度 | 容器 | 虚拟机 |
|------|------|--------|
| 隔离级别 | 进程级 | 硬件级 |
| 启动速度 | 毫秒/秒级 | 分钟级 |
| 资源占用 | 轻量 | 较重 |

Docker 容器在性能上接近原生，但隔离性弱于虚拟机。

### 2.3 生命周期与常用命令

```bash
docker run -d --name app -p 8080:80 nginx   # 创建并启动
docker ps                                     # 查看运行中容器
docker stop app                               # 停止
docker start app                              # 启动已停止的
docker rm app                                 # 删除
```

### 2.4 进入容器与日志

```bash
docker exec -it app /bin/bash    # 进入容器交互式 shell
docker logs -f app               # 实时查看日志
```

### 2.5 资源限制

通过 `--cpus`、`-m` 等参数限制容器资源使用：

```bash
docker run --cpus=1.5 -m 512m nginx
```

---

## 三、镜像（Image）

### 3.1 镜像分层原理

Docker 镜像是一个**只读模板**，采用**分层存储**。每一层都是只读的，容器运行时在镜像顶部添加一个可写层。镜像不可变——构建后无法修改，只能创建新镜像，这保证了生产环境与开发测试环境的一致性。

### 3.2 常用命令

```bash
docker pull nginx:1.25        # 拉取
docker images                 # 列出本地镜像
docker rmi nginx:1.25         # 删除
docker history nginx:1.25     # 查看分层历史
```

### 3.3 Dockerfile 详解

**核心指令**：

| 指令 | 作用 |
|------|------|
| `FROM` | 指定基础镜像 |
| `RUN` | 构建时执行命令 |
| `COPY` | 复制文件 |
| `WORKDIR` | 设置工作目录 |
| `ENV` | 设置环境变量 |
| `EXPOSE` | 声明端口 |
| `CMD` | 默认启动命令（可被覆盖） |
| `ENTRYPOINT` | 入口命令 |

### 多阶段构建

多阶段构建允许在**一个 Dockerfile 中使用多个 `FROM` 指令**，每个阶段可以命名并相互引用。核心机制是 `COPY --from=<阶段名>` 跨阶段复制文件。

```dockerfile
# 构建阶段
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o server

# 运行阶段
FROM alpine:3.18
COPY --from=builder /app/server /server
CMD ["/server"]
```

**优势**：编译使用完整 SDK 镜像，部署使用最小运行时镜像，显著减小最终镜像体积并缩小攻击面。

### 最佳实践与 .dockerignore

- 使用 `.dockerignore` 排除 `node_modules`、`.git`、日志等无关文件
- 基础镜像选择：优先 `alpine`、`slim` 或 **Docker Hardened Images**
- 基础镜像加固原则：移除不必要的 shell、包管理器、编译器、调试工具，减少攻击面
- 以非 root 用户运行容器


## 三、数据持久化

### Volume（推荐方式）

Volume 由 Docker 守护进程管理，不依赖操作系统，适合关键数据的持久化。**推荐使用 `--mount` 语法**：

```bash
docker run --mount type=volume,src=mydata,dst=/data nginx
```

Volume 的优势：更易于备份和迁移、可安全在容器间共享、支持远程存储驱动。

### Bind Mount

将宿主机路径直接挂载到容器，适合需要从宿主机和容器**同时访问**文件的场景：

```bash
docker run --mount type=bind,src=/host/path,dst=/container/path nginx
```

### tmpfs

数据存储在**内存**中，容器停止即丢失。适合临时缓存、敏感凭证等场景：

```bash
docker run --tmpfs /app/temp nginx
```

### 数据备份与迁移

Volume 数据存储在 Docker 管理的位置，可通过 `docker run --rm -v mydata:/data -v $(pwd):/backup alpine tar czf /backup/data.tar.gz -C /data .` 进行备份。


## 四、网络（Network）

### 网络模式

Docker 提供以下核心网络驱动：

| 驱动 | 说明 |
|------|------|
| **bridge** | 默认驱动，同一宿主机内容器通信 |
| **host** | 移除网络隔离，直接使用宿主机网络 |
| **none** | 完全隔离，无网络 |
| **overlay** | 连接多个 Docker 守护进程（Swarm/K8s） |
| **macvlan/ipvlan** | 为容器分配 MAC/IP 地址 |

### 自定义网络

**强烈建议使用用户自定义 bridge 网络**，而非默认 bridge。自定义网络提供**自动 DNS 解析**（容器可通过名称互相访问）、**更好的隔离性**（只有同一网络的容器可通信）、**动态连接/断开**能力。

```bash
docker network create my-net
docker run --network my-net --name app nginx
```

### 容器间通信

同一自定义网络中的容器可通过**容器名称**直接通信，无需知道 IP 地址。

### 端口映射

```bash
docker run -p 8080:80 nginx   # 将宿主机 8080 映射到容器 80
```

容器默认不对外暴露端口，必须通过 `-p` 或 `--publish` 显式发布。


## 五、镜像仓库（Registry）

### Docker Hub

公共仓库，默认拉取来源。登录后推送：

```bash
docker login
docker tag myapp username/myapp:v1
docker push username/myapp:v1
```

### 私有 Registry

快速部署基础 Registry：

```bash
docker run -d -p 5000:5000 --restart=always --name registry \
  -v /data/registry:/var/lib/registry registry:2
```

**注意**：基础 Registry 缺乏认证、删除接口和 Web UI。生产环境需配置 TLS 和认证。

### Harbor

Harbor 是**企业级首选**，提供 RBAC 权限控制、镜像复制、漏洞扫描（集成 Trivy/Clair）、Web UI 和审计日志。

```bash
# 离线安装
wget harbor-offline-installer-v2.x.x.tgz
tar xvf harbor-offline-installer-*.tgz
cd harbor && vim harbor.yml  # 配置 hostname、证书、存储
./install.sh --with-trivy    # 启用漏洞扫描
```

**硬件要求**：建议 4 核 CPU、8GB 内存、50GB 磁盘。

### 镜像标签与清理策略

**标签策略**：
- 开发：`<app>:dev-<git-commit>`
- 测试：`<app>:test-<build-number>`
- 生产：`<app>:v<major>.<minor>.<patch>`

**安全扫描**：
```bash
trivy image --severity CRITICAL,HIGH nginx:alpine
```

**清理**：
```bash
docker image prune -a              # 清理未使用镜像
docker system prune -a --volumes   # 彻底清理
```


## 六、Docker Compose

### 文件语法

Compose 文件（`compose.yaml`）定义多容器应用。每个服务可指定 `build`（引用 Dockerfile）或 `image`。

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
```

### 服务编排

**启动顺序**：`depends_on` 仅保证启动顺序，不保证依赖服务**就绪**。更稳健的做法是使用 **healthcheck**，让依赖服务通过健康检查后再启动。

```yaml
services:
  db:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s

  app:
    depends_on:
      db:
        condition: service_healthy
```

### 多环境配置（Profiles）

使用 **Profiles** 在单一 Compose 文件中管理不同环境的服务。未分配 profile 的服务始终启用，分配了 profile 的服务仅在激活对应 profile 时启动。

```yaml
services:
  app:
    # 始终启用

  debug-tool:
    profiles: [debug]

  frontend:
    profiles: [frontend]
```

```bash
docker compose --profile debug up          # 仅启动 debug 相关
docker compose --profile frontend --profile debug up  # 多 profile
docker compose --profile "*" up            # 所有 profile
```

### 常用命令

```bash
docker compose up -d          # 启动（后台）
docker compose up --build     # 重新构建并启动
docker compose down           # 停止并删除
docker compose logs -f app    # 查看日志
docker compose exec app sh    # 进入容器
docker compose run --rm app test  # 一次性任务
```


## 七、底层原理

### Namespace（命名空间）

Namespace 实现**资源隔离**。Docker 使用的核心 Namespace 类型：

| Namespace | 隔离内容 |
|-----------|---------|
| PID | 进程 ID |
| NET | 网络 |
| MNT | 挂载点 |
| UTS | 主机名/域名 |
| USER | 用户/组 |
| IPC | 进程间通信 |

通过 `clone()` 系统调用创建带有特定 flags 的进程，实现隔离。

### Cgroups（控制组）

Cgroups 实现**资源限制与核算**，管控 CPU、内存、网络、存储 I/O 等资源。

### UnionFS 与写时复制

UnionFS（联合文件系统）实现镜像的**分层、缓存和差异**能力。多个只读层叠加，容器启动时添加可写层。修改文件时触发**写时复制**——从只读层复制到可写层再修改。

### 容器运行时

Docker 守护进程（`dockerd`）处理容器的启动/停止，底层通过 `libcontainer` 调用 Namespace 和 Cgroup 实现隔离。现代 Docker 使用 `containerd` 和 `runc` 作为运行时组件。

**Kubernetes 与 Docker**：从 K8s 1.24 起，dockershim（Docker 作为容器运行时的特殊集成）已被移除。K8s 现在直接使用 containerd 或 CRI-O 作为运行时，但 Docker 构建的镜像仍然兼容。


## 八、实战化开发指南

### 开发环境容器化

使用 Compose 统一团队环境：

```yaml
services:
  app:
    build:
      context: .
      target: development
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development

  db:
    image: postgres:15
```

### CI/CD 集成

典型流水线：**构建镜像 → 运行测试 → 扫描漏洞 → 推送仓库 → 部署**。

```bash
docker build -t myapp:$CI_COMMIT_SHA .
docker run --rm myapp:$CI_COMMIT_SHA npm test
trivy image --severity CRITICAL myapp:$CI_COMMIT_SHA
docker push myapp:$CI_COMMIT_SHA
```

### 生产部署最佳实践

- **资源限制**：设置 CPU/内存 limits 和 reservations
- **健康检查**：使用 HEALTHCHECK 或 Compose healthcheck
- **重启策略**：`restart: unless-stopped`
- **日志限制**：`logging.options.max-size` 和 `max-file`

### 安全加固

**基础镜像加固**是第一步。加固镜像移除不必要的组件：

| 移除组件 | 原因 |
|----------|------|
| Shell（sh、bash） | 防止执行任意命令 |
| 包管理器 | 禁止构建后安装软件 |
| 编译器/解释器 | 防止注入恶意代码 |
| 调试工具 | 减少信息泄露风险 |

**运行安全**：以非 root 用户运行、只读根文件系统、限制 capabilities。

### 常见问题排查

```bash
docker inspect --format='{{.State.ExitCode}}' app   # 退出码
docker logs app                                       # 日志
docker system df                                      # 磁盘占用
docker system prune                                   # 清理
```

**macOS 磁盘文件过大**：Docker Desktop 的磁盘镜像文件可移动位置或调整最大大小。


## 九、进阶与生态

### Docker Swarm

Docker 原生的集群编排工具，支持服务定义、滚动更新、密钥管理。适合中小规模部署，但生态和功能不及 Kubernetes。

### Kubernetes 衔接

**从 Docker 到 K8s 的必然演进**：

| Docker 单机 | Kubernetes |
|-------------|------------|
| 手动扩容 | 自动扩缩容 |
| 手动重启故障容器 | 故障自愈 |
| 手动配置网络 | 内置服务发现和负载均衡 |
| 手动版本管理 | 滚动更新和回滚 |

K8s 使用 containerd 作为默认运行时，Docker 构建的镜像仍然可直接使用。

### 监控与日志

- **监控**：Prometheus + Grafana（cAdvisor 采集容器指标）
- **日志**：ELK（Elasticsearch + Logstash + Kibana）或 Loki + Grafana
- **Docker 自身**：`docker stats`、`docker events`

### 学习资源

- **官方文档**：https://docs.docker.com
- **Docker Hub**：https://hub.docker.com
- **Harbor**：https://goharbor.io
- **Trivy 安全扫描**：https://github.com/aquasecurity/trivy
- **Compose 规范**：https://compose-spec.io


以上笔记覆盖了你框架中的全部九个板块，在"〇、环境搭建"开头新增了 **Docker 概要介绍**，包含定义、核心价值、核心概念、架构、技术基础、适用场景和发展简史，帮助你在动手前建立整体认知。建议在学习过程中结合实际项目动手验证，尤其是网络、数据持久化和 Compose 部分。