Docker 可以让开发者打包他们的应用程序及依赖包到一个轻量级，可移植的容器中，然后发布到任何Linux容器上，也可以实现虚拟化。  
  
说的简单点，docker相当于一个虚拟机，它可以将你开发的应用程序，如web app 整体打包，打包内容包括运行环境（如：nodejs）和依赖（npm包）
    
**Docker 在前端基操无非就生成镜像，保存镜像，跑镜像三种，指令如下**
```
1. docker build -t name:ver . (生成镜像)
2. docker save -o name_ver.tar name:ver（保存镜像）
3. docker run -d -p xx:xx name:ver （跑镜像）-- xx 为端口号，前面的是对外暴露的端口
```  

当然在使用过程中只知道这些操作，肯定是不够的。
  
下面将以前端工程师的视角来详解docker的使用。  
  
一, 安装docker ，过程网上一搜一大把，给上链接以window 为列[docker安装](https://www.runoob.com/docker/windows-docker-install.html )   
注：安装过程不会像教程中那么顺畅。  
  
二, 使用docker， 在愉快的用Docker构建镜像之前，首先需要了解一下Dockerfile的知识，Dockerfile是由一系列命令和参数构成的脚本，这些命令应用于基础镜像并最终创建一个新的镜像.这里提供一个比较实用的Dockerfile教程(基于nuxt) [使用docker优雅的部署你的nuxtjs项目](https://segmentfault.com/a/1190000010396645)。   
  
代码如下  
````
FROM node:alpine as build
MAINTAINER kong
ENV NODE_ENV=production
ENV HOST 0.0.0.0
RUN mkdir -p /app
COPY . /app
WORKDIR /app
EXPOSE 80

#If the environment in China build please open the following comments
#如果在中国环境下构建请把下面注释打开 
RUN npm config set registry https://registry.npm.taobao.org
RUN npm config set sass_binary_site=https://npm.taobao.org/mirrors/node-sass/
#RUN npm install
RUN npm run build

CMD ["npm", "start"]

````
有了Dockerfile之后，将Dockerfile 放到项目目录下，然后就可以走上面的生成三连了。  
  
这里还是说一下使用过程中出现的问题。在build镜像的时候，因为项目中存在node-sass 和 sass-loader，也不知道是因为网的原因还是怎么的，总是走不通，于是把Dockerfile里面的npm install 和 npm build 换成了手动操作。也就是在跑之前，先得执行一下install和build ，当然依赖已经装了的话，只要build就ok了。  
  
当然，save 镜像之前，首先还是要验证镜像是否可以使用，这就需要先run镜像，跑完之后，控制台会输出相应的地址和端口号。为确保镜像的端口不被占用需要( **docker ps -a** ）查看已创建的容器信息.如果正在运行 则 （**docker stop containerID**）.运行之后，查看运行状态用   
（**docker logs images**）   
  
开发的时候肯定不会只创建一个镜像，这么多镜像的名字又不能全记下来，这个时候用（docker images）动动手指就能找到所有镜像。  
  
那么镜像太多，硬盘不够放小电影了怎么办？ 删就完事了 （**docker rmi imageID**）, 一个一个删太麻烦？ 来个批量删除的  
（**docker rmi $(docker images -q**) ）。  
 执行命令了，但是正在运行不让删，又不想一个个删，那就批量删  
（**docker kill $(docker ps -a -q)**）  
以上介绍的是使用docker进行build，save ，run及相关辅助操作。接下来是发布到远程服务器。  
  
我用的是mac， 所以打开终端,( **scp imageName username@host address : target folder**) , 此命令将刚save好文件上传到远程主机。    
上传完之后，再开个终端，连接远程主机 （**ssh username@host address**） ，获得 root权限 sudo-i , 加载已生成的tar包，然后执行run.    
浏览器输入访问地址+端口号，页面成功加载，收工喝咖啡☕️。
