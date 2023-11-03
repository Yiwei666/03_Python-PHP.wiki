### 1. rsync安装使用
---
- **介绍**

Rsync（Remote Sync）是一个开源的、功能强大的文件同步工具，用于在本地系统或远程系统之间高效、快速、安全地同步文件和目录。它最初由Andrew Tridgell开发，并且广泛应用于Linux和其他类Unix系统。Rsync使用rsync算法，该算法只传输源和目标之间的差异数据，因此在进行多次同步时可以大大减少数据传输量。

Rsync命令的基本语法如下：

```
rsync [OPTIONS] source destination
```

其中，source指定源文件或目录的路径，destination指定目标文件或目录的路径。在本地系统之间同步文件时，source和destination可以是本地路径，而在远程同步时，destination可以是远程服务器的地址和路径。

Rsync非常适用于备份、文件同步、远程备份等场景。

- **Ubuntu/Centos检查rsync是否安装**

大多数Linux发行版都支持rsync

```
which rsync
```

如果您已经安装了rsync，系统将显示rsync的安装路径。

- **Ubuntu/Centos安装命令**

ubuntu
```
sudo apt update
sudo apt install rsync
```

centos
```
sudo yum update
sudo yum install rsync
```

- **文件同步**

以下是在CentOS上使用rsync将文件同步到Ubuntu的示例命令：

```
rsync -avz /home/01_html/17_CET4/ user@ubuntu_server:/home/01_html/17_CET4/

rsync -avz /home/01_html/02_douyVideo/ root@128.19.1.4:/home/01_html/02_douyVideo/
```

解释一下命令中的参数：

- -a：归档模式，相当于使用了 -rlptgoD 参数，它将保持文件属性，包括权限、所有权、时间戳等。

- -v：详细模式，显示rsync传输的详细信息。

- -z：启用压缩传输，可以减少传输数据的大小，特别在网络带宽较小的情况下有帮助。

将命令中的user替换为您在Ubuntu系统上的用户名，比如root，ubuntu_server替换为Ubuntu服务器的IP地址或主机名。

运行该命令后，rsync会将源目录/home/01_html/17_CET4/下的所有文件和子目录（如果有的话）复制到目标目录/home/01_html/17_CET4/中，并确保两个目录保持同步。

请注意，当您第一次运行rsync命令时，它可能需要一些时间来复制所有文件。在后续运行中，rsync只会传输文件的差异部分，从而提高同步效率。

最后，确保源目录和目标目录的路径正确，并且您有足够的权限在目标服务器上写入数据。如果需要密码，rsync会提示您输入目标服务器上的用户密码。如果您想避免输入密码，可以使用SSH密钥来进行无密码认证。

注意：Rsync是一个文件同步工具，它不会在目标服务器上自动创建目录。如果目标目录不存在，rsync将无法找到目标位置，并且同步将失败。在运行rsync命令之前，请确保在目标服务器上创建了空的目标目录。



### 2. 定时同步脚本
---

```
#!/bin/bash

# 定义源目录和目标服务器信息
source_dir="/home/01_html/02_douyVideo/"
target_server="root@128.19.1.4"
target_dir="/home/01_html/02_douyVideo/"

# 执行rsync命令
rsync -avz "$source_dir" "$target_server:$target_dir"

```

为您提供一个bash脚本，用于每隔一个小时自动执行rsync命令来实现文件同步。在脚本中，我们将使用cron作业调度器来实现定时执行。

首先，您需要创建一个名为sync_script.sh的文本文件，并将以上内容复制到其中：

保存文件后，还需要添加执行权限：

```
chmod +x sync_script.sh
```

接下来，我们将设置cron作业调度器来每隔一个小时执行脚本。打开终端并输入以下命令来编辑cron表：

```
crontab -e
```

在最后添加以下行：

```
0 * * * * /path/to/sync_script.sh
```

请将/path/to/sync_script.sh替换为实际脚本文件的路径。

这里的0 * * * *表示脚本将在每小时的0分钟执行一次。第一个星号表示分钟，第二个星号表示小时。其他星号表示日期、月份和星期几，我们将其保留为星号，表示对这些字段不进行限制。


### 3. SSH密匙认证
---

对于涉及到需要输入密码的命令，例如rsync连接到远程服务器时需要输入密码，自动化脚本中需要考虑如何避免手动输入密码。

有几种方法可以实现自动化密码输入，其中最常用的是使用SSH密钥认证而不是密码来进行服务器之间的连接。SSH密钥认证允许您在两台服务器之间建立安全的连接，而无需输入密码。

1. A服务器生成SSH密钥（如果您尚未生成过）：

```
ssh-keygen -t rsa
```

按照提示一路回车，不需要设置密码。这将在您的主目录下的.ssh文件夹中生成公钥id_rsa.pub和私钥id_rsa。

如果之前生成过密匙文件，可使用如下命令查看

```
ls -al ~/.ssh
```

不确定是否已将公钥复制到B服务器上，你可以尝试使用 ssh 命令测试连接到B服务器。如果你的公钥已经在B服务器上，连接应该会成功；否则，你可能会收到连接失败的消息。

```
ssh user@B_server
```
替换 user 为你在B服务器上的用户名，B_server 为B服务器的地址。使用如下命令可以退出远程登陆

```
exit
```

2. 将公钥复制到目标服务器B上：

在A服务器终端输入

```
ssh-copy-id root@128.199.14.4
```

这将把您的公钥复制到服务器B上的~/.ssh/authorized_keys文件中，从而允许您使用SSH密钥认证登录。

3. 更新脚本sync_script.sh，使用rsync命令进行文件同步，而无需输入密码
