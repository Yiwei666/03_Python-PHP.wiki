
# 1. Linux下PHP的安装和配置

### 1. ubuntu安装PHP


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

要将 siteTestUrl.txt 文件的权限设置为 rw-rw-rw-，并将所有者设置为 nginx 用户，可以使用以下命令：
```
chmod 666 siteTestUrl.txt
chown nginx:nginx siteTestUrl.txt
```




### 3. 浏览器php调用vps中的python脚本进行读取和写入

在 Linux 文件系统中，对于目录来说，执行权限是必需的。这是因为执行权限控制着对目录的访问能力，而不仅仅是目录中的文件本身。

执行权限（Execute）对目录的作用如下：

    进入目录：如果目录没有执行权限，用户将无法进入该目录，也无法查看或访问目录中的文件和子目录。

    访问目录内容：执行权限允许用户查看目录中的文件和子目录的列表。

没有执行权限的目录会阻止用户对其内容的访问，即使用户具有对目录中文件的读取和写入权限。这是因为要访问目录中的文件，用户需要先进入目录。

在您的情况下，如果您希望 Web 服务器（如 Nginx 或 Apache）能够访问并下载位于 /home/01_html/02_douyVideo 目录下的 MP4 视频文件，您需要确保该目录具有执行权限。这样，Web 服务器用户（如 www-data）将能够进入目录并访问其中的文件。

请注意，对于文件本身而言，执行权限没有实际意义，因此在设置文件权限时，执行权限可以忽略。但对于涉及到目录的访问和操作，执行权限是必需的。



### 4. php会话设置   


- **会话session_start()报错**

当设置了登陆脚本后，如果日志文件出现如下类似报错：
```
PHP message: PHP Warning:  session_start(): Failed to read session data: files (path: /var/lib/php/session)
```
可进行如下设置
```
sudo chown -R nginx:nginx /var/lib/php/session
```

- **使用会话（session）跟踪用户登录状态**

```php
<?php
session_start();
// If the user is not logged in, redirect to the login page
if (!isset($_SESSION['loggedin']) || $_SESSION['loggedin'] !== true) {
  header('Location: login.php');
  exit;
}

// If the user clicked the logout link, log them out and redirect to the login page
if (isset($_GET['logout'])) {
  session_destroy(); // destroy all session data
  header('Location: login.php');
  exit;
}
```

1. 在PHP中，会话超时时间的设置在 `php.ini` 文件中。你可以搜索 `session.gc_maxlifetime` 这个配置项，它表示会话的最大生命周期，以秒为单位。默认值可能是比较小的，比如 1440 秒（24分钟）。

   - 对于ubuntu系统，`php.ini`通常位于`/etc/php/7.4/fpm/php.ini`目录，

     相关参数如下：
    
     ```
     session.gc_maxlifetime = 3600
     ;       setting session.gc_maxlifetime to 1440 (1440 seconds = 24 minutes):
     ```
    
     查找相关关键词的命令如下
   
     ```
     grep  session.gc_maxlifetime  /etc/php/7.4/fpm/php.ini
     ```

   - 对于centos系统，`php.ini`通常位于`/etc/php.ini`目录

3. 如果你想延长会话的持续时间，你可以将这个值设置为更大的数值。比如，将其设置为 3600 表示会话在一个小时内不会过期。

4. 请记得在修改 `php.ini` 文件后，你需要重新启动你的 Web 服务器才能使修改生效。

```
systemctl restart nginx
```



### 5. `php-fpm.conf` 和 `www.conf` 配置文件区别


`php-fpm.conf` 和 `www.conf` 是 PHP-FPM 的两个不同配置文件，各自负责不同的配置项。

1. `php-fpm.conf`： 这是 PHP-FPM 的主配置文件，包含一些全局设置，例如：

* 进程管理方式（dynamic、static、ondemand）
* 全局的进程池配置（默认值，最小和最大进程数等）
* 日志设置
* 等等

该文件通常包含 PHP-FPM 的全局配置，但不包括具体的池（pool）配置。

2. `www.conf`：这是一个 PHP-FPM 池（pool）的配置文件。PHP-FPM 支持多个池，每个池可以有自己的配置。每个池一般对应一个网站或一个应用程序，以便进行更灵活的管理。`www.conf` 是一个默认的池配置文件，负责配置默认的 PHP-FPM 池，但你也可以创建其他池的配置文件。

在 `www.conf` 中，你可以配置：
* 池的名称
* 监听的地址和端口
* 进程池的配置（最小和最大进程数、启用或禁用动态进程等）
* 用户和组权限
* 以及其他与该池相关的设置

池配置文件允许你为不同的站点或应用程序定义不同的 PHP-FPM 配置。

总的来说，`php-fpm.conf` 包含全局设置，而 `www.conf` 包含特定池的设置。这种划分允许你更灵活地管理 PHP-FPM 的配置，使其适应不同的需求。


# 2. windows下PHP的安装和配置

在windows环境中配置php解释器非常简单，只需要将解释器的压缩包解压并把路径写入到系统的环境变量中即可，然后可在vs code中进行调试和开发

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240102-220745.png" alt="Image Description" width="500">
</p>

### 1. 下载php解释器

- 下载网址：https://windows.php.net/download

可直接下载 `VS16 x64 Thread Safe`版本的[zip压缩包](https://windows.php.net/downloads/releases/php-8.3.1-nts-Win32-vs16-x64.zip)

- 可以在D盘中自定义的`英文目录`下解压缩

### 2. 配置环境变量

以下是添加环境变量的步骤：

1. 在win10左下角搜索框直接搜索`环境变量`，点击`“环境变量”`按钮

2. 在`系统变量`中找到`“Path”`变量，选中它，然后点击`“编辑”`按钮。

3. 添加 PHP 路径：在编辑环境变量窗口中，点击`“新建”`按钮，然后输入你解压 PHP 文件夹的完整路径，比如 `D:\software\19_php_software\php-8.3.1-Win32-vs16-x64`，点击`“确定”`。

4. 验证是否成功：打开一个新的命令提示符或 PowerShell 窗口，输入 `php -v`，如果看到 PHP 版本信息，说明 PHP 已经成功添加到环境变量中。

5. 现在，你就可以在命令行中直接运行 PHP，并在 IDE 中配置这个 PHP 解释器进行开发和调试。




# 参考资料




