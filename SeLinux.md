参考：
[Fedora下查看SeLinux状态及关闭SeLinux](http://blog.csdn.net/sinat_34439107/article/details/70214295)
[Fedora 下禁用、启用SeLinux（fedora与windows共享问题解决）](http://blog.csdn.net/pingrui1234/article/details/7671376)
## 查看SELinux状态
* `/usr/sbin/sestatus -v`
* `getenforce`

## 关闭SELinux
* 设置SELinux 成为permissive模式 <br />
`setenforce 0`
* 设置SELinux 成为enforcing模式 <br />
`setenforce 1`