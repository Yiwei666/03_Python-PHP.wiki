

# 1. 查看目录树及文件名

- **cmd窗口**
```
tree /F
```

- **Linux系统**

```
yum update
yum install tree
tree
```

可以使用tree命令的-L选项来指定要显示的层级深度。例如，要显示当前目录的一级和二级子目录，可以运行以下命令：

```
tree -L 2                # 只显示两层深度
```

只显示目录，不显示文件

```
tree -d             
```


- **结合less命令来查看目录结构**

less命令允许您以分页的方式浏览文本，这样可以避免在屏幕上一次性显示太多内容。

要在tree命令中使用less，请使用以下命令：

```
tree | less
```

这将通过管道将tree的输出传递给less命令。然后，您可以使用以下按键进行滚动：

* 向下滚动一页：按空格键或向下箭头键。
* 向上滚动一页：按"b"键或向上箭头键。
* 向下滚动一行：按"j"键。
* 向上滚动一行：按"k"键。
* 退出less查看：按"q"键。

这样，您可以通过逐页或逐行滚动来查看完整的目录结构。


# 2. cmd常见命令/windows快捷键

### 1. 重要快捷键及作用

1. `Ctrl + Alt + Delete`

在Windows系统中，`Ctrl + Alt + Delete` 是一个系统级的快捷键组合，用于执行一些重要的系统操作。通常，按下`Ctrl + Alt + Delete`将会打开Windows安全选项屏幕，提供以下功能：

- 锁定计算机： 这个选项可以锁定计算机，要求用户输入密码才能再次访问系统。

- 切换用户： 允许多个用户在同一台计算机上登录，并在它们之间切换。

- 注销： 注销当前用户，返回到登录屏幕。

- 启动任务管理器： 打开Windows任务管理器，可以查看和结束正在运行的进程和应用程序。

这个组合键的主要目的是提供一种在系统遇到问题或需要用户进行安全操作时的紧急访问方式。例如，如果系统无响应，用户可以通过Ctrl + Alt + Delete组合键来打开任务管理器，从而结束不响应的进程。

当任务栏卡住时，可以使用该快捷键打开任务管理器，找到并右键“ Windows资源管理器 ”将它重启即可



### 2. windows快捷键

```
Ctrl+Shift+Esc 打开“任务管理器”
Ctrl + Alt + Delete  终结电脑异常状态
Ctrl+Shift+N 新建文件夹
Ctrl+Esc 显示开始菜单
Ctrl + F  在当前文档或web页面进行查找
Ctrl+O  当前程序中打开文件
Ctrl+W 关闭程序/web页面/窗口
CTRL+ALT+A  QQ截图工具
Ctrl+鼠标拖动  快速创建副本
Ctrl+Shift+T：恢复被误删掉的网页
Ctrl+shift+N  无痕模式打开浏览器器
Ctrl+N：快速创建同级界面
Ctrl + H：查找和替换


Win 显示/隐藏开始菜单
Win + D  显示桌面
Win + E 打开文件资源管理器（计算机）
Win+M 最小化所有窗口
Win + I 打开设置
Win + L  锁屏
Win + Q 快速打开搜索
Win + R  打开运行窗口
Win + S ：打开搜索 小娜
Win + X ： 等于在左下角开始图标右键
Win +左/右：贴靠左/右一半窗口
Win +上/下 ：上下缩小/放大当前窗口
Win + Shift + S：Windows自带截图
Win + Tab：显示已打开的应用和桌面
Win+Home 最小化/还原所有其他窗口
Win+T 切换任务栏中选项
Win+Shift+T 反向切换任务栏中选项
Win + Ctrl + D 创建虚拟桌面
Win + Ctrl + F4 关闭当前虚拟桌面
Win + Ctrl + ← 向左切换虚拟桌面
Win + Ctrl + → 向右切换虚拟桌面
win+。（句号键） 表情包
windows+G  录屏


Alt+F4  快速关闭窗口/程序
Alt + Tab  在打开的项目之间切换
Alt + Esc  当前窗口最小化
Alt + 空格 + N 当前窗口最小化
Alt + 空格 + X 最大化当前窗口
Alt+ 双击文件：查看文件属性
Alt+ Enter：查看文件属性，尤其是文件/文件夹大小
Alt + Enter：鼠标选中文件夹后，直接按下键盘上的 Alt 和回车键，会立即弹出属性窗口。
Alt + 0150：松开 Alt 键即可生成中短线（–）


Shift+字母：按出字母的大写
```

### 3. cmd命令

```
tree/f ：cmd窗口中查看文件结构
appwiz.cpl：程序和功能
control：打开控制面版
compmgmt.msc ：打开计算机管理
cleanmgr: 打开磁盘清理工具
desk.cpl：进入屏幕分辨率设置
diskmgmt.msc：磁盘管理
explorer：打开资源管理器
logoff：注销命令
mspaint  ：画图板
main.cpl：鼠标属性
magnify：放大镜实用程序
mstsc：远程桌面连接
notepad ：记事本
ncpa.cpl：网络连接
osk：屏幕键盘
OptionalFeatures：打开“打开或关闭Windows功能”对话框
PowerShell：提供强大远程处理能力
Rstrui：系统还原
snippingtool：截图工具，支持无规则截图
write 打开写字板

shutdown -s -t 600：表示600秒后自动关机
shutdown -a ：可取消定时关机
shutdown -r -t 600：表示600秒后自动重启


jupyter notebook                            # 使用默认浏览器打开
jupyter notebook --browser=firefox          # 指定浏览器打开


F1帮助
F2重命名
F3 在windows中搜索文件
F5刷新
F8开机时进入菜单模式
F11切换全屏，再按F11退出全屏
F12查看源代码/文档另存为


PPT快捷键中的“Alt”键
Alt+F9（显示/隐藏参考线）

```


# 3. office快捷键

## 1. word

### 1. 清除段落或文字格式

1. 在Microsoft Word中，清除选中段落或文字的格式（即恢复到默认格式）的快捷键通常是 Ctrl + Spacebar（清除字符格式）和 Ctrl + Q（清除段落格式）。

### 2. word通配符查找和替换

1. 通配符查找

```css
# 1. 查找两个`"和"`之间内容
\"(*?)\"

# 2. 查找两个`/和/`之间内容
\/(*?)\/

# 3. 查找两个`[和]`之间内容
\[*?\]

```

2. 通配符替换

1. 在查找选项卡中输入需要查找的`通配符`，然后选中`阅读突出显示`，通配符匹配的内容会变成`黄色高亮显示`，这是后续设置选中内容格式的基础。

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240925-150359.png" alt="Image Description" width="700">
</p>

2. 接下来切换到`替换`选项卡，然后设置替换后的`格式`，点击`全部替换`即可，注意`替换为`后的输入栏为空即可。

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240925-150843.png" alt="Image Description" width="700">
</p>


## 2. Excel

### 1. 排序

1. 表格中的第一行参与排序，即不勾选数据包含标题

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241029-091144.png" alt="Image Description" width="900">
</p>


## 3. ppt

1. 在PowerPoint（PPT）中输入下标的通用快捷键是使用“Ctrl”+“=”（即按住Ctrl键的同时按下等号键）。
2. 图形组合使用 `ctrl + G`，取消图形组合`ctrl + shift + G`

### 1. 图片不压缩

1. 粘贴到ppt的图片不压缩

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241029-103554.png" alt="Image Description" width="700">
</p>

2. 设置灰色背景

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241029-103529.png" alt="Image Description" width="700">
</p> 

### 2. 添加快速访问工具栏：

- 右键点击`“水平居中”`选项，选择`“添加到快速访问工具栏”`。

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241031-153408.png" alt="Image Description" width="900">
</p>





# 4. windows常见设置

### 1. 禁用以太网

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240426-164344.png" alt="Image Description" width="1000">
</p>


# 5. 浏览器

### 1. chrome

1. 使用快捷键尝试恢复：

如果你刚刚不小心关闭了多个窗口，你可以连续使用快捷键`Ctrl+Shift+T`（`Windows/Linux`）或`Cmd+Shift+T`（Mac）来尝试重新打开关闭的窗口。每按一次这个快捷键，Chrome会尝试恢复最近关闭的一个窗口或标签页。如果你连续操作，可能可以恢复到倒数第二次关闭的窗口。










