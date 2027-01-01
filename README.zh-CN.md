[English](README.md) | 简体中文

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/plausible/community-edition/refs/heads/v2.1.1/images/logo_dark.svg" width="300">
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/plausible/community-edition/refs/heads/v2.1.1/images/logo_light.svg" width="300">
        <img src="https://raw.githubusercontent.com/plausible/community-edition/refs/heads/v2.1.1/images/logo_light.svg" width="300">
    </picture>
</p>

<p align="center">
    一份自托管 <a href="https://plausible.io/blog/community-edition">Plausible Community Edition</a> 的入门指南
</p>

---

### 前置条件

- 你的机器上必须安装 **[Docker](https://docs.docker.com/engine/install/)** 和 **[Docker Compose](https://docs.docker.com/compose/install/)**。
- **CPU** 必须支持 **SSE 4.2** 或 **NEON** 及以上指令集（ClickHouse 的硬性要求）。
- 建议至少配备 **2 GB 内存**，这样运行 ClickHouse 和 Plausible 时才不必担心 OOM。

### 快速开始

#### 1. 克隆本仓库

```console
$ git clone -b v3.2.2 --single-branch https://github.com/plausible/community-edition plausible-ce
Cloning into 'plausible-ce'...

$ cd plausible-ce

$ ls -1
clickhouse/
compose.yml
LICENSE
README.md
```

#### 2. 创建并配置你的[环境](https://docs.docker.com/compose/environment-variables/)文件

```console
$ touch .env
$ echo "BASE_URL=https://plausible.example.com" >> .env
$ echo "SECRET_KEY_BASE=$(openssl rand -base64 48)" >> .env

$ cat .env
BASE_URL=https://plausible.example.com
SECRET_KEY_BASE=...unique secret key base...
```

请确保 `$BASE_URL` 设置为**你计划托管该服务的实际域名**。该域名必须有一条指向你服务器的 DNS 记录，才能正常解析并自动签发 Let's Encrypt TLS 证书。下一步会进一步说明。

同时请确保 `$SECRET_KEY_BASE` 设置为至少 **64 字节**的字符串。

> [!TIP]
> 如果只是想在本机评估 CE，请设置 `BASE_URL=http://localhost:8000`（或你系统上的任意其他端口）。

#### 3. 通过 [compose 覆盖文件：](https://github.com/plausible/community-edition/wiki/compose-override)将 Plausible 服务器暴露到公网

```sh
$ echo "HTTP_PORT=80" >> .env
$ echo "HTTPS_PORT=443" >> .env

$ cat > compose.override.yml << EOF
services:
    plausible:
        ports:
            - 80:80
            - 443:443
EOF
```

设置 `HTTP_PORT=80` 和 `HTTPS_PORT=443` 会启用 Let's Encrypt TLS 证书的自动签发。如果你打算把 Plausible 运行在[反向代理](https://github.com/plausible/community-edition/wiki/reverse-proxy)后面，也可以选择其他值。

> [!TIP]
> 如果只是想在本机评估 CE，只需设置 `HTTP_PORT` 并将其暴露为上一步的系统端口即可。例如 `BASE_URL=http://localhost:8000` 且服务器 `HTTP_PORT=80` 时，`ports` 覆盖应写成 `- 8000:80`。

#### 4. 使用 Docker Compose 启动各项服务：

```console
$ docker compose up -d
```

#### 5. 访问 `$BASE_URL` 上的实例并创建第一个用户。

> [!NOTE]
> Plausible CE 由我们的云服务订阅用户资助。
>
> 如果你认识可能[觉得 Plausible 有用](https://plausible.io/?utm_medium=Social&utm_source=GitHub&utm_campaign=readme)的人，希望能帮忙推荐给他们。

### Wiki

关于安装、升级、配置和集成的更多信息，请参阅我们的 [wiki。](https://github.com/plausible/community-edition/wiki)

### 联系

- 发布公告请前往 [GitHub releases。](https://github.com/plausible/analytics/releases)
- 有问题或需要建议请前往 [GitHub discussions。](https://github.com/plausible/analytics/discussions/categories/self-hosted-support)
