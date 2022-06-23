> fcitx5逐渐成熟，推荐使用[fcitx5][fcitx5]与[fcitx5-rime][fcitx5-rime]来使用Rime键道6
> 声明：我在此使用的是Manjaro Linux拥有的是基于Archlinux体系的包管理系统，其他发行版请根据自己使用的发行版来调整包管理器命令
Debian系发行版系统 可结合 [Debian安装Fcitx5][Debian安装Fcitx5教程] 来查看本教程

# 一、安装fcitx5、fcitx5-rime等一套输入程序
> 若你已添加archlinuxcn源，可能软件包会重复，可添加较新的版本包

安装 fcitx5 fcitx5-gtk fcitx5-qt fcitx5-rime fcitx5-configtool
``` sh
yay -S fcitx5 fcitx5-gtk fcitx5-qt fcitx5-rime fcitx5-configtool
```
> 各包功能及作用：
[fcitx5-gtk][fcitx5-gtk] [fcitx5-qt][fcitx5-qt] 对 GTK、QT 程序的支持
[fcitx5-rime][fcitx5-rime] 对rime的支持
[fcitx5-configtool][fcitx5-configtool] fcitx5GUI配置程序

安装fcitx5推荐的主题包
``` sh
yay -S fcitx5-material-color
```
> 各包功能及作用：
[fcitx5-material-color][Fcitx5-Material-Color] 一款使用 Material Design 配色的 fcitx5 皮肤，旨在模仿 Windows 10 自带输入法的 UI。

# 二、配置Fcitx输入法
## 1. 添加系统环境变量
编辑文件(没有则创建) `~/.pam_environment`
vi/vim
```
vim ~/.pam_environment
```
添加：
```
GTK_IM_MODULE=fcitx5
XMODIFIERS=@im=fcitx
QT_IM_MODULE=fcitx5
```
保存并退出(:x)
## 2. 设置开机自启动fcitx5
> KDE桌面环境可以在
系统设置→开机与关机→自动启动中 选择 添加 Fcitx5即可可以忽略添加`~/.xprofile`

使用echo ${XDG_SESSION_TYPE}命令查看，如果是x11用户，则还应当在~/.xprofile添加如下内容：
```
fcitx5 &
```
从而配置开机自启动

## 3.配置启动Fcitx-rime
在系统设置中找到输入法选项，将中洲韵(Rime)调为首选
> 不同桌面环境略有差异，请根本自己的桌面环境调整

# 三、添加rime键道输入方案
## 1. 克隆rime键道仓库到本地
```
git clone https://gitee.com/xkinput/Rime_JD
```
## 2.将rime方案同步到fcitx-rime目录下
在此示例使用命令拷贝
```
#切入rime键道目录
cd Rime_JD 

# 转移原始Rime目录备份
mv ~/.local/share/fcitx5/rime ~/.local/share/fcitx5/rime-bak

# 创建fcitx5的rime数据目录，并拷贝rime键道6方案数据与配置文件
mkdir ~/.local/share/fcitx5/rime
cp rime/* ~/.local/share/fcitx5/rime
cp Tools/SystemTools/rime/{xkjd6.schema.yaml,xkjd6dz.schema.yaml} ~/.local/share/fcitx5/rime
```
完成后，请选择桌面任务栏输入方案右键，重新部署。
等待部署完成后，按Ctrl + `(Tab正上方的键)选择键道6方案即可完成

尝试使用键道6输入文字，祝你顺利

> PS: 若步骤中遇到问题，请在Issue或是评论留下你的问题

[fcitx5]: https://github.com/fcitx/fcitx5 "Fcitx5"
[fcitx5-rime]: https://github.com/fcitx/fcitx5-rime "Fcitx5-rime"
[fcitx5-gtk]: https://github.com/fcitx/fcitx5-gtk "Fcitx5-GTK"
[fcitx5-qt]: https://github.com/fcitx/fcitx5-qt "Fcitx5-Qt"
[fcitx5-configtool]: https://github.com/fcitx/fcitx5-configtool "Fcitx5的GUI配置程序"
[Fcitx5-Material-Color]: https://github.com/hosxy/Fcitx5-Material-Color "Fcitx5-Material-Color"
[Debian安装Fcitx5教程]: https://iovxw.net/p/fcitx5/ "Debian 安装 Fcitx5 教程"