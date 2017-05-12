centos(6.5)下使用nginx搭建google镜像：

# 首先记录下centos下搭建nginx的要点，避免再次踩坑：
1. yum下没有nginx包，因此无法yum install nginx
2. nginx依赖其他安装包， 具体见： http://www.cnblogs.com/hanyinglong/p/5102141.html
3. 安装pcre错误解决：http://blog.csdn.net/jiajiano6/article/details/10929773

# 接着是如何配置nginx.conf来快速搭建google mirror
具体请参考： https://github.com/catchstar/ngx_http_google_filter_module

注意点：
server 配置的里的 resolver， 是配置dns解析服务器， 需要用命令cat /etc/resolv.conf 来查询获得， 多个dns服务器可以多填