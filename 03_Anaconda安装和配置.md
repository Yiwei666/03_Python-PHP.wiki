# 1. centos/ubuntu安装anaconda

1. **下载anaconda安装包**

```bash
curl -O https://repo.anaconda.com/archive/Anaconda3-2023.09-0-Linux-x86_64.sh
```

anaconda官网：https://www.anaconda.com/download#downloads 

注意下载链接会实时更新，如果系统内存比较小的话，建议安装[Miniconda](https://docs.conda.io/projects/miniconda/en/latest/miniconda-install.html)

2. **按照提示进行安装**

- 进入到anaconda安装包所在的文件夹下面，执行下述命令，然后输入Enter。

```bash
bash Anaconda3-2023.09-0-Linux-x86_64.sh
```

出现如下提示

```
Welcome to Anaconda3 2023.09-0

In order to continue the installation process, please review the license
agreement.
Please, press ENTER to continue
>>>
```

- 继续输入Enter，按空格键阅读许可证，然后输入yes。

```
Anaconda3 will now be installed into this location:
/root/anaconda3

  - Press ENTER to confirm the location
  - Press CTRL-C to abort the installation
  - Or specify a different location below

[/root/anaconda3] >>>
```

- 上面提示选择安装路径，默认在`/root/anaconda3` 路径下安装。输入Enter使用默认路径。然后等待安装（建议不要在root目录下安装，因为某些脚本无法获取该目录的权限）。更改默认安装目录只需要输入其他新的路径即可。注意提前在记事本中将新路径编辑好，然后粘贴到终端中。

- 输入yes，初始化conda

```
Do you wish to update your shell profile to automatically initialize conda?
This will activate conda on startup and change the command prompt when activated.
If you'd prefer that conda's base environment not be activated on startup,
   run the following command when conda is activated:

conda config --set auto_activate_base false

You can undo this by running `conda init --reverse $SHELL`? [yes|no]
```

在bashrc中会自动添加如下初始化部分

```sh
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/00_software/02_anaconda/install/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/00_software/02_anaconda/install/etc/profile.d/conda.sh" ]; then
        . "/home/00_software/02_anaconda/install/etc/profile.d/conda.sh"
    else
        export PATH="/home/00_software/02_anaconda/install/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

3. **修改环境变量**

- 编辑 bashrc

```
vi ~/.bashrc
```

- 添加如下部分，注意替换为实际的python安装路径

```
# 在.bashrc文件底部添加  

# 为了避免与其他服务器用户产生命令冲突, 使用自己自定义的 alias python 替代python 
alias python='/home/00_software/02_anaconda/install/bin/python'   

#这里写anaconda的安装路径
export PATH="/home/00_software/02_anaconda/install/bin:$PATH"
```

注意：请确保在别名中加入完整的路径，尤其是别名定义中不能少了斜杠(/)。错误示例`alias python='home/00_software/01_anaconda/install/bin/python'
`

- 更新 bashrc

```
source ~/.bashrc
```

- 查看conda版本

```
conda --version
```

# 2. Anaconda 卸载

由于Anaconda安装后大约有7个G，硬盘占用较大，可卸载安装Miniconda，占用大概为600MB

🔹 官方教程 https://docs.anaconda.com/free/anaconda/install/uninstall/

### 1. ubuntu卸载命令

1. Open your terminal application.

2. (Optional) Remove any conda initialization scripts from all your terminal shell profiles by running the following command:

```sh
conda activate
conda init --reverse --all
```
- 运行上述命令，显示`modified      /root/.bashrc`

```sh
(base) root@iZ2zedzqu2rkbkjdyr6ofpZ:/home/00_software/anaconda3# conda activate
(base) root@iZ2zedzqu2rkbkjdyr6ofpZ:/home/00_software/anaconda3# conda init --reverse --all
no change     /home/00_software/anaconda3/condabin/conda
no change     /home/00_software/anaconda3/bin/conda
no change     /home/00_software/anaconda3/bin/conda-env
no change     /home/00_software/anaconda3/bin/activate
no change     /home/00_software/anaconda3/bin/deactivate
no change     /home/00_software/anaconda3/etc/profile.d/conda.sh
no change     /home/00_software/anaconda3/etc/fish/conf.d/conda.fish
no change     /home/00_software/anaconda3/shell/condabin/Conda.psm1
no change     /home/00_software/anaconda3/shell/condabin/conda-hook.ps1
no change     /home/00_software/anaconda3/lib/python3.11/site-packages/xontrib/conda.xsh
no change     /home/00_software/anaconda3/etc/profile.d/conda.csh
modified      /root/.bashrc
no change     /root/.zshrc
no change     /root/.config/fish/config.fish
no change     /root/.xonshrc
no change     /root/.tcshrc
```


- 第二条命令会删除`bashrc`文件中的如下初始化部分

```sh
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/00_software/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/00_software/anaconda3/etc/profile.d/conda.sh" ]; then
        . "/home/00_software/anaconda3/etc/profile.d/conda.sh"
    else
        export PATH="/home/00_software/anaconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```


3. Remove your entire anaconda3 directory with `rm -rf`. Depending on your installation, this directory will be in your root folder or in your opt folder.

Note

To uninstall Miniconda, replace anaconda3 with `miniconda3`.

```sh
# The following are a few examples of how you
# may need to delete your Anaconda folder
rm -rf anaconda3
rm -rf ~/anaconda3
rm -rf ~/opt/anaconda3
```

4. (Optional) If you have created any environments outside your `anaconda3` directory, you can manually delete them to increase available disc space on your computer.

5. Close and reopen your terminal to refresh it. You should no longer see `(base)` in your terminal prompt.



# 3. Miniconda安装

### 1. Anaconda和Miniconda区别

Anaconda和Miniconda都是用于管理和分发Python和其它数据科学包的工具。它们之间的主要区别在于安装和包管理方面的大小和方式。

1. Anaconda:

- 完整发行版： Anaconda提供了完整的数据科学生态系统，包括众多的科学计算、数据分析和机器学习库。这包括但不限于NumPy、Pandas、Matplotlib、Scikit-learn等。
- 大规模： 安装Anaconda会占用相对较大的磁盘空间，因为它预装了许多库和工具，适用于许多不同的科学计算和数据分析任务。

2. Miniconda:

- 轻量级发行版： Miniconda是一个更小巧的发行版，仅包含conda包管理器和最基本的Python。它没有预装大多数数据科学包，允许用户按需安装所需的包。
- 自定义： Miniconda的设计理念是让用户更加自由地选择和配置他们的环境，而不是强制预装许多包。用户可以使用conda命令安装需要的包，构建自己的定制化环境。


### 2. Miniconda安装教程

🔹 官网：https://docs.conda.io/projects/miniconda/en/latest/

1. 下载安装

```
# 下载安装包
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# 安装
bash Miniconda3-latest-Linux-x86_64.sh

# 后续安装参考anaconda，几乎相同
```

2. 添加环境变量

```
# 在.bashrc文件底部添加  

# 为了避免与其他服务器用户产生命令冲突, 使用自己自定义的 alias python 替代python 
alias python='/home/00_software/miniconda/bin/python'   

#这里写anaconda的安装路径
export PATH="/home/00_software/miniconda/bin:$PATH"
```

注意：请确保在别名中加入完整的路径，尤其是别名定义中不能少了斜杠(/)。错误示例`alias python='home/00_software/01_anaconda/install/bin/python'
`

最后记得
```
source ~/.bashrc
```

3. 显示当前环境中所有安装的软件包及其版本号

```
conda list
```

# 参考资料


1. 将word文档转换为pdf文档
```
from docx2pdf import convert
convert("word1.docx")
```