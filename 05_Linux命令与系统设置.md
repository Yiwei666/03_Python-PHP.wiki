### 1. CentOS添加新普通用户并设置密码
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

- 获取访问某个网站返回的状态码

```
curl -I http://example.com
```

- 获取 HTML 内容，并将其保存到名为 output.html 的文件中

```
curl -o  output.html  http://www.example.com
```


### 3. Linux常用命令
---

```shell

tree -L 2                             # 显示不同层级深度的目录，2代表，显示一级和二级目录

nohup bash sync_script.sh &           # 后台运行bash脚本，此处bash脚本名为sync_script.sh

jobs                                  # 查看当前shell中的后台作业

ps aux | grep sync_script.sh          # 查找与特定脚本相关的进程信息，此处脚本为 sync_script.sh

cat /etc/os-release     # 查看Linux发行版和版本信息

curl ifconfig.me        # 从命令行中获取当前设备的公共IP地址

ss -tuln                # 列出所有正在监听的 TCP 和 UDP 端口，并显示其对应的应用名称

free -h                 # 命令用于显示系统内存的使用情况

df -h                   # 查看硬盘使用情况

du -h filename          # 要查看文件的大小以MB作为单位，你可以使用以下命令：

du -sh .                # 这将显示当前目录及其所有子目录的大小，以 MB 为单位

find /path/to/directory -type f | wc -l                     # 计算特定目录中的文件数量

ls -1 | wc -l                                               # 查看当前目录下文件数量

reboot                                                      # 重启linux系统

systemctl list-unit-files --type=service --state=enabled    # 查看所有开机自启动的服务

systemctl list-units --type=service --state=running         # 查看已经启动的服务（包括开机自启动的服务）

systemctl is-enabled <service_name>                         # 查看某个具体服务的开机自启动状态： 

systemctl enable <service_name>                             # 设置开机自启动的服务

ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime     # ubuntu系统中将时间设置为中国时间

touch filename.txt                                          # 使用touch命令创建一个空白文本文件

vi filename.txt                                             # 使用Vi编辑器

nano filename.txt                                           # 使用Nano编辑器

ping -n 10 example.com                                      # windows系统查看访问某个网站的延迟

ping -c 4 example.com                                       # linux系统查看访问某个网站的延迟

date +%s                                                    # 查看时间戳
                  
 
```

- 使用ps命令找到特定脚本的进程ID（PID），然后使用kill命令终止该进程。例如：

```
ps aux | grep script_name.sh
```

这将列出所有包含 "script_name.sh" 的进程，然后找到对应的进程ID（通常在第二列），最后使用 kill 终止该进程：
```
kill PID
```

其中，PID 是进程ID。


### 4. 端口和服务查看

- **netstat命令**：要显示所有正在侦听的端口及其相关的进程

```
netstat -tuln
```
输出示例
```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
tcp        0      0 127.0.0.1:40000         0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.54:53           0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.1:6010          0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.1:10087         0.0.0.0:*               LISTEN     
tcp6       0      0 ::1:6010                :::*                    LISTEN     
tcp6       0      0 :::80                   :::*                    LISTEN     
tcp6       0      0 :::22                   :::*                    LISTEN     
tcp6       0      0 :::2000                 :::*                    LISTEN     
tcp6       0      0 :::3000                 :::*                    LISTEN     
udp        0      0 127.0.0.54:53           0.0.0.0:*                          
udp        0      0 127.0.0.53:53           0.0.0.0:* 
```


- **ss命令**：要显示正在侦听的套接字

```
ss -tuln
```
输出示例
```
Netid            State             Recv-Q            Send-Q                        Local Address:Port                          Peer Address:Port            Process            
udp              UNCONN            0                 0                                127.0.0.54:53                                 0.0.0.0:*                                  
udp              UNCONN            0                 0                             127.0.0.53%lo:53                                 0.0.0.0:*                                  
tcp              LISTEN            0                 1024                              127.0.0.1:40000                              0.0.0.0:*                                  
tcp              LISTEN            0                 511                                 0.0.0.0:443                                0.0.0.0:*                                  
tcp              LISTEN            0                 511                                 0.0.0.0:80                                 0.0.0.0:*                                  
tcp              LISTEN            0                 4096                          127.0.0.53%lo:53                                 0.0.0.0:*                                  
tcp              LISTEN            0                 4096                             127.0.0.54:53                                 0.0.0.0:*                                  
tcp              LISTEN            0                 128                               127.0.0.1:6010                               0.0.0.0:*                                  
tcp              LISTEN            0                 4096                              127.0.0.1:10087                              0.0.0.0:*                                  
tcp              LISTEN            0                 128                                   [::1]:6010                                  [::]:*                                  
tcp              LISTEN            0                 511                                    [::]:80                                    [::]:*                                  
tcp              LISTEN            0                 4096                                      *:22                                       *:*                                  
tcp              LISTEN            0                 511                                       *:2000                                     *:*                                  
tcp              LISTEN            0                 511                                       *:3000                                     *:* 
```


- **lsof命令**：要列出使用特定端口（例如端口3000）的进程

```
lsof -i :3000
```
输出示例
```
COMMAND       PID USER   FD   TYPE   DEVICE SIZE/OFF NODE NAME
node\x20/ 1147634 root   20u  IPv6  7456983      0t0  TCP *:3000 (LISTEN)
```


- **nmap命令**：要扫描本地主机上的开放端口

```
nmap localhost
```
输出示例
```
Starting Nmap 7.92 ( https://nmap.org ) at 2023-08-16 16:36 CST
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0000030s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 995 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
443/tcp  open  https
2000/tcp open  cisco-sccp
3000/tcp open  ppp

Nmap done: 1 IP address (1 host up) scanned in 0.08 seconds
```

请记住，您可能需要管理员权限（例如，sudo）来查看所有信息，因为一些进程可能归不同的用户所有。

### 5. ubuntu系统设置
---

- **SSH会话超时设置**

默认情况下，SSH 会话可能会在一段时间后自动断开连接以保护安全。你可以通过更改 SSH 配置来延长会话超时时间。

在远程服务器上的 /etc/ssh/sshd_config 文件中，找到以下行并进行修改：

```
# ClientAliveInterval 0
# ClientAliveCountMax 3
```

将这些行解除注释并进行修改，例如：

```
ClientAliveInterval 60
ClientAliveCountMax 3
```

重新启动 SSH 服务，使新的配置生效。在终端中执行以下命令：

```
systemctl restart ssh
```

这将在 60 秒内没有活动时发送一个保持活动的消息，并在超过 3 次之后终止连接。








