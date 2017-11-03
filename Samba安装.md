参考：<br />
[fedora25 下配置samba](http://www.cnblogs.com/lixiangqin/p/6200637.html)<br />
[【Fedora20】 samba配置](http://blog.csdn.net/joeblackzqq/article/details/39087455)<br />
[fedora21下ssh和防火墙设置](http://blog.csdn.net/u012948976/article/details/49126313)<br />
[samba的简单用法总结](http://www.cnblogs.com/lemon-le/p/6096166.html)<br />
[Ubuntu下配置支持Windows访问的samba共享](http://blog.csdn.net/i_chips/article/details/19191957)<br />

## 新建目录
`mkdir /home/youthdou/Share` <br />
`chmod o+rw /home/youthdou/Share`

## 配置SELinux
`semanage fcontext -a -t samba_share_t "/home/youthdou/Share(/.*)?`<br />
`restorecon -R -v /home/youthdou/Share </pre>`

## 配置防火墙
`firewall-cmd --permanent --add-service=samba` 

## 安装Samba服务
`yum install samba`

## 配置samba
`vim /etc/samba/smb.conf` <br />
[youthdou]  
     comment = Directory of youthdou  
     path = /home/youthdou/Share  
     public = no  
     writable = yes  
     valid users = youthdou  
     create mask = 0700  
     directory mask = 0700  
     browseable = yes

## 添加用户
`smbpasswd -a USER`

## 启动服务
`service smb start`
