Welcome to the 03_Python-PHP wiki!


### 1. ubuntu安装PHP
---

参考：https://github.com/Yiwei666/04_-configure-file

- ubuntu系统中php的安装，

```
apt update
 
apt install php-fpm php-mysqlnd php-gd php-mbstring
 
systemctl enable php7.4-fpm

```

- 查看已安装的 PHP 扩展列表：

```
php -m
```

- 查看特定扩展的详细信息，您可以使用以下命令，将 extension_name 替换为您要查看的扩展名称：

```
php -i | grep extension_name

php -i | grep xml

```

### 2. php读写权限设置   
***
要将 siteTestUrl.txt 文件的权限设置为 rw-rw-rw-，并将所有者设置为 nginx 用户，可以使用以下命令：
```
chmod 666 siteTestUrl.txt
chown nginx:nginx siteTestUrl.txt
```




### 3. 浏览器php调用vps中的python脚本进行读取和写入
***
在 Linux 文件系统中，对于目录来说，执行权限是必需的。这是因为执行权限控制着对目录的访问能力，而不仅仅是目录中的文件本身。

执行权限（Execute）对目录的作用如下：

    进入目录：如果目录没有执行权限，用户将无法进入该目录，也无法查看或访问目录中的文件和子目录。

    访问目录内容：执行权限允许用户查看目录中的文件和子目录的列表。

没有执行权限的目录会阻止用户对其内容的访问，即使用户具有对目录中文件的读取和写入权限。这是因为要访问目录中的文件，用户需要先进入目录。

在您的情况下，如果您希望 Web 服务器（如 Nginx 或 Apache）能够访问并下载位于 /home/01_html/02_douyVideo 目录下的 MP4 视频文件，您需要确保该目录具有执行权限。这样，Web 服务器用户（如 www-data）将能够进入目录并访问其中的文件。

请注意，对于文件本身而言，执行权限没有实际意义，因此在设置文件权限时，执行权限可以忽略。但对于涉及到目录的访问和操作，执行权限是必需的。



### 4. php会话设置   
***

当设置了登陆脚本后，如果日志文件出现如下类似报错：
```
PHP message: PHP Warning:  session_start(): Failed to read session data: files (path: /var/lib/php/session)
```
可进行如下设置
```
sudo chown -R nginx:nginx /var/lib/php/session
```

