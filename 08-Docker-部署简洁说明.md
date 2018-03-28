## 采用Docker 部署方式的需要有Docker相关经验

1、docker 安装学习
   * [guide](http://www.runoob.com/docker/docker-tutorial.html)
   * [Docker镜像常用命令](http://www.itmuch.com/docker/04-docker-command-images/)

2、若采用docker-compose编排方式，需要安装docker-compose，项目compose文件[guide](https://github.com/liuweijw/fw-cloud-framework/tree/master/doc/docker)
   * 编译：docker-compose build
   * 启动：docker-compose up -d
   * 资源回收： docker-compose down

   ![部署目录](https://github.com/liuweijw/fw-cloud-framework/blob/master/doc/pic/7.png)

3、遇到config-server找不到eureka server 建议处理
   ~~~
    查看/etc/hosts文件中是否有127.0.0.1对应主机名，如果没有则添加
    127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 izwzxxxxxxxxdeeeyz(主机名)
    ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
    
    查看主机名：hostname 命令
   ~~~