1. 用sudo service ssh start启动sshd服务,之后可以通过进程查看sshd进程已在运行<br>
2. adduser创建新用户 passwd 用户名 设置密码
3. 最常用的方法是ps aux,然后再通过管道使用grep命令过滤查找特定的进程,然后再对特定的进程进行操作。<br>
ps aux | grep program_filter_word,ps -ef |grep tomcat<br>
ps -ef|grep java|grep -v grep 显示出所有的java进程，去处掉当前的grep进程。 <br>
ifconfig命令用于显示或设置网络设备<br>
4. 增加虚拟内存<br>
`$sudo dd if=/dev/zero of=/swapfile bs=1024 count=1024k`<br>
`$sudo mkswap /swapfile`<br>
`$sudo swapon /swapfile`<br>
5. which python 返回python的位置 chmod -x aa.py 给文件增加权限<br>
在py脚本头部加上 #!/usr/bin/python 即python解释器的位置 
6. 查看端口占用 netstat -lnp或者lsof 