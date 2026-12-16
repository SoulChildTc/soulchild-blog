# 解决docker升级后不兼容问题Error Response From Daemon: Unknown Runtime Specified Docker-Runc

<!--more-->
解决办法：
1、将docker-runc替换为runc
grep -rl 'docker-runc' /var/lib/docker/containers/ | xargs sed -i 's/docker-runc/runc/g' 
2、重启docker 
systemctl restart docker


---

> 作者: SoulChild  
> URL: https://www.soulchild.cn/post/2795/  

