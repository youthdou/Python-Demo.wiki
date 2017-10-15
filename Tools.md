## 虚拟机centos下找不到共享文件夹
参考：
[虚拟机centos下找不到共享文件夹](http://blog.csdn.net/roodyszz2013/article/details/56276173#reply)

[vmhgfs-fuse permission denied issue](https://unix.stackexchange.com/questions/310458/vmhgfs-fuse-permission-denied-issue)

1. 安装VMWare Tools
2. 查看使用的共享文件夹

`vmware-hgfsclient`
3. CentOS挂载共享文件夹

`sudo vmhgfs-fuse .host:/share /mnt/hgfs`
4. 分配共享文件夹的权限

`sudo vmhgfs-fuse -o nonempty,allow_other .host:/Share /mnt/hgfs`
