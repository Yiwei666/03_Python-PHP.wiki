# 1. 云服务器socks代理

如果你在 A 地，已经能够通过浏览器进行 web 上网，并且你拥有 B 地 X 云服务器的 root 密码，你可以按照以下步骤设置 B 地 X 云服务器的代理流量：

1. SSH 连接到 B 地的 X 云服务器： 打开终端（或命令提示符），使用以下命令连接到 B 地的 X 云服务器。将 your_server_ip 替换为实际的服务器 IP 地址，your_username 替换为你的服务器用户名。

```bash
ssh root@your_server_ip
```
输入服务器的 root 密码进行连接。

2. 编辑 SSH 配置文件： 打开 SSH 服务器的配置文件，通常是 /etc/ssh/sshd_config。

```bash
vi /etc/ssh/sshd_config
```
确保以下配置项的值设置为 yes：

```bash
AllowTcpForwarding yes
```
如果修改了配置文件，请保存并退出。

3. 重启 SSH 服务： 在编辑完配置文件后，重新启动 SSH 服务以使更改生效。

```bash
systemctl restart ssh
```
4. 设置 SOCKS 代理： 在你的本地终端中，使用以下命令通过 SSH 创建 SOCKS 代理。将 your_server_ip 替换为实际的服务器 IP 地址。

```bash
ssh -D 1080 root@your_server_ip
```

这会在本地 1080 端口启动一个 SOCKS 代理。

5. 配置本地浏览器： 打开你的本地浏览器设置，找到网络或代理设置，配置浏览器使用 SOCKS 代理。将代理服务器地址设置为 localhost 或 127.0.0.1，端口为 1080（或你在上一步中指定的端口）。该插件[Proxy SwitchyOmega](https://chromewebstore.google.com/detail/padekgcemlokbadohgkifijomclgjgif) 可实现浏览器代理。

测试： 现在，你的浏览器流量应该通过 B 地的 X 云服务器进行代理。你可以访问网站并确保流量经过了 B 地的服务器。

请注意，这个设置仅影响你当前使用的浏览器，如果你希望整个系统的网络流量都通过代理，可能需要其他设置。

# 2. ssh登录

- ssh无法远程登陆cloudcone云服务器

如果 xshell远程登陆vps时，提示找不到匹配的host key算法，则需要更改SSH配置： 

登录到VPS （以 root 用户身份，通过 SSH 协议连接到指定 IP 地址的主机上，并使用默认的 SSH 端口（22））

在cmd窗口或者任意云服务器上执行如下命令

```
ssh root@ip -p 22
```

输入初始化cloudcone云服务器时发送到邮箱的root密码


检查SSH配置文件（通常是/etc/ssh/sshd_config）

```
grep "HostKey" /etc/ssh/sshd_config
```

```
root@Ubuntu22:~# grep "HostKey" /etc/ssh/sshd_config
#HostKey /etc/ssh/ssh_host_rsa_key
#HostKey /etc/ssh/ssh_host_ecdsa_key
#HostKey /etc/ssh/ssh_host_ed25519_key
```

去掉注释，并保存配置文件

```
vi /etc/ssh/sshd_config
```

重启SSH服务并查看状态

```
service ssh restart

systemctl status ssh
```

如果显示无法加载密匙文件，

```
error: Unable to load host key: /etc/ssh/ssh_host_ecdsa_key
error: Unable to load host key: /etc/ssh/ssh_host_ed25519_key
```

则需要检查密匙文件是否存在

```
ls -l /etc/ssh/ssh_host_ecdsa_key
ls -l /etc/ssh/ssh_host_ed25519_key
```

如果缺少这些文件或者文件权限不正确，你可以使用以下命令重新生成它们：

```
sudo dpkg-reconfigure openssh-server
```

最后重启SSH服务

```
sudo service ssh restart
```
