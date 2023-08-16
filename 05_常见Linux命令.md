### 1. 要在 CentOS 系统中添加新的普通用户并设置密码
---
使用 root 用户登录或以具有 root 权限的用户身份登录。

- 执行以下命令添加新的普通用户，将 "newuser" 替换为您要创建的用户名：

```
useradd newuser
```

- 设置该用户的密码，请运行以下命令，并按照提示输入新用户的密码：

```
passwd newuser
```

系统会提示您输入密码两次进行确认。

注意：密码输入时不会显示在屏幕上，这是正常的安全特性。

- 超级用户（root）可以通过使用su命令切换到普通用户名
```
su - <username>
```

### 2. 查看vps 8000端口服务
---
```
curl http://localhost:8000
```

将vps本地回环地址8000端口上的应用服务进行反向代理，nginx配置文件新增如下location块

```
        location / {
            proxy_pass http://127.0.0.1:8000; # 替换为您Node.js应用的监听地址
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }

```

- netstat命令：要显示所有正在侦听的端口及其相关的进程

```
netstat -tuln
```

- ss命令：要显示正在侦听的套接字

```
ss -tuln
```

- lsof命令：要列出使用特定端口（例如端口3000）的进程

```
lsof -i :3000
```

- nmap命令：要扫描本地主机上的开放端口

```
nmap localhost
```

请记住，您可能需要管理员权限（例如，sudo）来查看所有信息，因为一些进程可能归不同的用户所有。



### 3. Linux常用命令
---
```
cat /etc/os-release     # 查看Linux发行版和版本信息

curl ifconfig.me        # 从命令行中获取当前设备的公共IP地址

ss -tuln                # 列出所有正在监听的 TCP 和 UDP 端口，并显示其对应的应用名称

free -h                 # 命令用于显示系统内存的使用情况

df -h                   # 查看硬盘使用情况

reboot                  # 重启linux系统

systemctl list-unit-files --type=service --state=enabled    # 查看所有开机自启动的服务

systemctl list-units --type=service --state=running         # 查看已经启动的服务（包括开机自启动的服务）

systemctl is-enabled <service_name>                         # 查看某个具体服务的开机自启动状态： 

systemctl enable <service_name>                             # 设置开机自启动的服务

ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime     # ubuntu系统中将时间设置为中国时间

touch filename.txt                                          # 使用touch命令创建一个空白文本文件

vi filename.txt                                             # 使用Vi编辑器

nano filename.txt                                           # 使用Nano编辑器




```
