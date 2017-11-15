## 查看系统版本
* Ubuntu <br />
`lsb_release -a`

* CentOS <br />
`cat /etc/os-release`

## Ubuntu更换软件源
参考：http://www.cnblogs.com/dtiove/p/5917263.html

## Ubuntu安装SSH
参考：[Ubuntu环境下SSH的安装及使用](http://blog.csdn.net/netwalk/article/details/12952051) <br />
* 安装命令：`sudo apt-get install openssh-server` <br />

* 查看是否安装成功：`ps -e | grep ssh` <br />

## deb包安装
参考：[添加、删除和更新应用程序](https://help.ubuntu.com/kubuntu/desktopguide/zh_CN/manual-install.html) <br />
`sudo dpkg -i 软件包名.deb`

## [新增用户](https://github.com/youthdou/Python-Demo/wiki/%E6%96%B0%E5%A2%9E%E7%94%A8%E6%88%B7)

## [SeLinux](https://github.com/youthdou/Python-Demo/wiki/SeLinux)

## [Samba安装](https://github.com/youthdou/Python-Demo/wiki/Samba%E5%AE%89%E8%A3%85)

## find命令
只查找当前目录下，不搜索任何当前目录下的所有子目录 <br />
`find . -maxdepth 1 -name "*sql"`