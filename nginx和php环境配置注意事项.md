Welcome to the 03_Python-PHP wiki!

### php读写权限设置   
要将 siteTestUrl.txt 文件的权限设置为 rw-rw-rw-，并将所有者设置为 nginx 用户，可以使用以下命令：
```
chmod 666 siteTestUrl.txt
chown nginx:nginx siteTestUrl.txt
```

***

### php会话设置   
当设置了登陆脚本后，如果日志文件出现如下类似报错：
```
PHP message: PHP Warning:  session_start(): Failed to read session data: files (path: /var/lib/php/session)
```
可进行如下设置
```
sudo chown -R nginx:nginx /var/lib/php/session
```
