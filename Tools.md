## 虚拟机centos下找不到共享文件夹
参考：<br/>
[虚拟机centos下找不到共享文件夹](http://blog.csdn.net/roodyszz2013/article/details/56276173#reply)<br/>
[vmhgfs-fuse permission denied issue](https://unix.stackexchange.com/questions/310458/vmhgfs-fuse-permission-denied-issue)

1. 安装VMWare Tools
2. 查看使用的共享文件夹<br/>
`vmware-hgfsclient`<br/>
3. CentOS挂载共享文件夹<br/>
`sudo vmhgfs-fuse .host:/Share /mnt/hgfs/Share`<br/>
4. 分配共享文件夹的权限<br/>
`sudo vmhgfs-fuse -o nonempty,allow_other .host:/Share /mnt/hgfs/Share`
