### 1. ubuntu系统安装Docker
---
- 安装docker

```
curl -fsSL get.docker.com -o get-docker.sh&&sh get-docker.sh &&systemctl enable docker&&systemctl start docker
```

参考资料：https://github.com/Evil0ctal/Douyin_TikTok_Download_API#%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F%E4%BA%8C-docker

- 检查Docker版本

```
docker --version
```

- 检查Docker服务状态

```
systemctl status docker
```




### 2. 常用docker命令
---

```
docker ps                              # 列出当前正在运行的 Docker 容器

docker ps -a                           # 该命令将显示所有容器的列表，包括正在运行的容器和已经停止的容器。每个容器的信息包括容器的 ID、镜像名称、状态、创建时间等。

docker-compose up -d                   # 运行命令,让容器在后台运行，
                                       # 命令会根据当前目录下的 docker-compose.yml 文件的定义，启动指定的服务。
                                       # -d 标志表示以守护进程（后台）模式运行服务，即服务将在后台继续运行而不会占用当前终端。

docker restart <容器名称或容器ID>       # 重启容器

docker logs -f <container_name>        # 命令用于查看指定 Docker 容器的日志输出。在这个命令中，-f 参数表示 "follow"，即实时跟踪日志输出的更新。

docker rm -f <container_name>          # 命令用于强制删除指定的 Docker 容器。

docker stop <container_name>           # 命令停止正在运行的容器。

```

### 3. 删除docker服务流程
---

在Ubuntu系统中，您可以使用以下步骤来删除特定的Docker服务（容器）：

1. 查看运行中的容器： 首先，您需要查看当前正在运行的Docker容器，以确定要删除的容器的名称或ID。使用以下命令列出正在运行的容器：

```
docker ps
```

这将显示所有正在运行的容器及其相关信息。

2. 停止容器： 如果要删除的容器正在运行，请先停止它。使用以下命令停止特定的容器（将<容器名称或ID>替换为实际的容器名称或ID）：

```
docker stop <容器名称或ID>
```

3. 删除容器： 一旦容器停止，您可以使用以下命令删除容器（将<容器名称或ID>替换为实际的容器名称或ID）：

```
docker rm <容器名称或ID>
```

如果容器删除成功，它将不再出现在docker ps命令的输出中。

4. 删除镜像（可选）： 如果您也想删除与容器关联的镜像，可以使用以下命令删除镜像（将<镜像名称或ID>替换为实际的镜像名称或ID）：

```
docker rmi <镜像名称或ID>
```

注意：只有在没有其他容器依赖此镜像时，才能成功删除镜像。

请注意，删除容器和镜像是不可逆的操作，请确保您真正想要执行这些操作。在删除容器或镜像之前，最好备份重要数据或配置。



