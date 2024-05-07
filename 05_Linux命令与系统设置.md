# 1. CentOS添加新普通用户并设置密码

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

# 2. 查看vps 8000端口服务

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


# 3. Linux常用命令


```shell 
> filename.txt                        # 清空txt文本内容

wc -l 1.txt                           # 查看1.txt文件行数

nproc                                 # 显示核心数

lscpu                                 # 显示CPU相关信息

tree -L 2                             # 显示不同层级深度的目录，2代表，显示一级和二级目录

tree -d                               # 只显示目录，不显示文件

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

du -sh /path/to/directory                                   # 显示指定目录的大小

find /path/to/directory -type f | wc -l                     # 计算特定目录中的文件数量

ls -1 | wc -l                                               # 查看当前目录下文件数量

ls -l folder | wc -l                                        # 查看指定目录的文件数量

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

1. 使用ps命令找到特定脚本的进程ID（PID），然后使用kill命令终止该进程。例如：

```
ps aux | grep script_name.sh
```

- 常见的进程状态及其表示

| 状态 | 描述                 | 详细解释                                 |
|------|----------------------|------------------------------------------|
| R    | 运行                 | 进程正在运行或在运行队列中等待执行。      |
| S    | 休眠                 | 进程处于休眠状态，即等待某些事件的发生。|
| D    | 不可中断休眠         | 进程正在等待不可中断的事件，通常在等待硬件资源，如磁盘I/O。|
| T    | 停止                 | 进程被停止或暂停，通常由于收到SIGSTOP、SIGTSTP、SIGTTIN或SIGTTOU信号。|
| Z    | 僵尸                 | 进程已经终止，但其父进程尚未调用wait()来获取其终止状态，因此进程仍然存在于进程表中。|
| I    | 空闲                 | 进程正在等待输入。                       |
| W    | 页换出               | 进程的页被换出到交换空间。               |
| <    | 高优先级             | 进程的优先级较高。                       |
| N    | 低优先级             | 进程的优先级较低。                       |
| +    | 前台进程组           | 进程是其作业的前台进程。                 |
| <    | 后台进程组           | 进程是其作业的后台进程。                 |



这将列出所有包含 "script_name.sh" 的进程，然后找到对应的进程ID（通常在第二列），最后使用 kill 终止该进程：
```
kill PID
```

其中，PID 是进程ID。



2. 暂停进程

```sh
kill -STOP pid
```

执行完后之后，下面的T代表暂停

```
root     2577942  0.0  0.3   7368  3092 pts/3    T    20:35   0:00 bash /home/01_html/55_HubermanLab/download_mp3.sh
```


3. 继续执行脚本

```sh
kill -CONT pid
```


# 4. 端口和服务查看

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

# 5. ubuntu系统设置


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

# 6. Linux shell命令

```sh
# 列出文件和目录
ls -F                  # 区分文件和目录
ls -a		       # 显示隐藏文件
ls -F -R 	       # 列出包含子目录的文件
ls -FR                 # 同上
ls -l                  # 显示各文件详细信息
touch file1 file2 ...  # 创建多个文件
ls -l my_script        # 过滤器
ls -l my_scr?pt        # 问号代表任意单个字符
ls -l my_scr*pt        # 星号代表零个或多个字符
ls f[a-i]ll            # 字母范围[a-i]
ls -l f[!a]ll          # 惊叹号将不需要的内容排除在外

# 处理文件
cp source destination                                   # 复制文件
cp -i test_one test_two                                 # 复制前询问
cp -i test_two Documents/                               # 将文件复制到目录中
cp -R Documents/ NewDocuments/                          # 复制目录
ln -s test_file slink_test_file                         # 创建软链接（符号链接）文件
ls -i *test_file                                        # 查看文件或目录的inode编号
ln test_one hlink_test_one                              # 创建硬链接
ls -li *test_one                                        # 显示inode编号以及长列表
mv fall fzll                                            # 重命名文件
mv /home/christine/fzll /home/christine/NewDocuments/   # 移动文件
mv NewDocuments OldDocuments                            # 移动整个目录及其内容
rm -i fall                                              # 删除文件
ls -ld New_Dir                                          # 查看目录
mkdir -p New_Dir/SubDir/UnderDir                        # 批量创建目录和子目录
rmdir Blank_Dir/                                        # 删除空目录
rm -ir TestDir                                          # 删除目录及文件
rm -rf TestDir                                          # 删除目录树

file my_file  	                # 查看文件类型
cat -n  test1  	                # -n给所有行加上行数
cat -b test1  	                # -b给有文本的行加上行号
cat -T  test1	                # 不让制表符出现
more file 		        # 空格或Enter 逐行向前
less file  		        # 是less命令能够识别上下键以及上下翻页键，q退出，pageup 和pagedown可用于翻页
tail file		        # 命令会显示文件最后几行的内容（文件的“尾部”）。默认情况下，它会显示文件的末尾10行
tail -n 2 file 	                # 可以向tail命令中加入-n参数来修改所显示的行数，如最后2行
head file		        # head命令，顾名思义，会显示文件开头那些行的内容
head -n file	                # 头n行

# 环境变量
env或printenv		        # 要查看全局变量，可以使用env或printenv命令。
printenv HOME		        # 显示个别环境变量值，如HOME变量
echo $HOME		        # 也可以使用echo显示变量的值
ls $HOME			# 显示HOME目录

ps -ef		                # 查看系统上运行的所有进程
top		                # 实时显示进程
kill PID		        # 结束一个进程
killall http*	                # 结束了所有以http开头的进程，比如Apache Web服务器的httpd服务
mount		                # 用来挂载媒体的命令
df		                # 在某个设备上还有多少磁盘空间
df -h		                # 会把输出中的磁盘空间按照用户易读的形式显示，通常用M来替代兆字节，用G替代吉字节
du		                # ，du命令会显示当前目录下所有的文件、目录和子目录的磁盘使用情况，它会以磁盘块为单位来表明每个文件或目录占用了多大存储空
sort file2		        # sort命令按照会话指定的默认语言的排序规则对文本文件中的数据行排序
sort -n file2	                # 告诉sort命令把数字识别成数字而不是字符，并且按值排序。
sort -M file3	                # 如果用-M参数，sort命令就能识别三字符的月份名，并相应地排序。

# 搜索数据
grep three file1	        # 在文件file1中搜索能匹配模式three的文本
grep t file1	                # 在文件file1中搜索能匹配模式t的文本
grep -v t file1	                # 如果要进行反向搜索（输出不匹配该模式的行），可加-v参数。
grep -n t file1	                # 如果要显示匹配模式的行所在的行号，可加-n参数。
grep -c t file1	                # 如果只要知道有多少行含有匹配的模式，可用-c参数。
grep -e t -e f file1	        # 如果要指定多个匹配模式，可用-e参数来指定每个模式。
grep [tf] file1	                # 正则表达式中的方括号表明grep应该搜索包含t或者f字符的匹配

# 归档数据
tar -cvf test.tar test/ test2/	# 创建了名为test.tar的归档文件，含有test和test2目录内容
tar -tf test.tar		# 列出tar文件test.tar的内容（但并不提取文件）
tar -xvf test.tar		# 通过这一命令从tar文件test.tar中提取内容。

history		                # 要查看最近用过的命令列表，可以输入不带选项的history命令。
alias -p		        # 要查看当前可用的别名，使用alias命令以及选项-p。
alias li='ls -li'	        # 可以使用alias命令创建属于自己的别名。

Setting local user-defi ned variables
my_variable=Hello	        # assigning the variable to a value using the equal sign
my_variable="Hello World"	# If you need to assign a string value that contains spaces, you need to use a single or double
                                # quotation mark to delineate the beginning and the end of the string
unset my_variable	        # 删除环境变量
```

# 7. alias别名

### 1. 别名设置

如果你想要永久保存别名，以便在下次登录时仍然可用，你需要将别名添加到你的shell配置文件（比如`.bashrc`或`.bash_profile`）中。

```sh
vi ~/.bashrc
```

在Linux系统中，你可以编辑用户主目录下的.bashrc文件，添加如下一行：

```sh
alias pingavg='python /home/01_html/ping_timeAverage.py'
```

然后运行以下命令使修改生效：

```sh
source ~/.bashrc
```

这样，你就可以使用 pingavg 来代替原来的长命令了。例如：

```
pingavg
```

这样做的好处是你可以轻松地定义自己的命令别名，使得在终端中输入命令更加简便。

你可以使用`alias`命令来查看已经创建过的别名。

```
alias
```

### 2. 一个别名对应多个命令

一个别名对应多个命令，在别名的定义中使用分号（;）将两个或多个命令串联起来

```
alias cdhtml='cd /home/01_html; ls -l'
```



# 8. cron定时任务

- 查看系统日志

```bash
cat /var/log/syslog | grep CRON
```

- 输出重定向

```bash
*/2 * * * * /home/00_software/miniconda/bin/python /home/01_html/02_emailEngSent.py >> /home/01_html/cron.log 2>&1         # 每2分钟执行一次

28 13 * * * /home/00_software/miniconda/bin/python /home/01_html/02_emailEngSent.py >> /home/01_html/cron.log 2>&1         # 每天13:28执行
```

🔹  世界协调时 UTC 

世界协调时（Coordinated Universal Time，缩写为UTC）是国际时间标准，用于协调世界各地的时间。UTC基于原子钟的测量，其秒的定义是由铯原子的振荡周期决定的。

UTC的目的是提供一个在全球范围内一致的时间标准，以便协调各种活动，如航空、电信和计算机网络。在UTC中，一天被分为24小时，每小时分为60分钟，每分钟分为60秒。

需要注意的是，UTC并不是一个时区，而是一种时间标准。时区是在UTC的基础上建立的，将时间调整为特定地区的本地时间。例如，中国标准时间（CST）是UTC+8，表示比协调世界时快8小时。

UTC的引入旨在解决世界各地使用不同时间标准的问题，以便更好地协调全球的时间活动。UTC也是全球定位系统（GPS）等许多国际标准中使用的时间标准。

- **查看UTC命令**

```
date -u
```

**注意：有的云服务器，比如cloudcone是基于UTC执行定时任务，而不是基于当前系统的日期和时间**



