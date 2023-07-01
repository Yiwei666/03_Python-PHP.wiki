常用docker命令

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