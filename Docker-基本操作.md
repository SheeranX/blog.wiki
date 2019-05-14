Docker 可以让开发者打包他们的应用程序及依赖包到一个轻量级，可移植的容器中，然后发布到任何Linux容器上，也可以实现虚拟化。<br>
说的简单点，docker相当于一个虚拟机，它可以将你开发的应用程序，如web app 整体打包，打包内容包括运行环境（如：nodejs）和依赖（npm包）；<br>
### Docker 在前端基操无非就生成镜像，保存镜像，跑镜像三种，指令如下
1. docker build -t name:ver . (生成镜像)
2. docker save -o name_ver.tar name:ver（保存镜像）
3. docker run -d -p xx:xx name:ver （跑镜像）
<br>
当然在使用过程中只知道这些操作，肯定是不够的。
<br>
下面将以前端工程师的视角来详解docker的使用。
<br>
一, 安装docker ，过程网上一搜一大把，给上链接以window 为列 （[docker安装（win）](https://www.runoob.com/docker/windows-docker-install.html))；注：安装过程不会像教程中那么顺畅。
<br>
二, 使用docker， 在愉快的用Docker构建镜像之前，首先需要了解一下Dockerfile的知识，Dockerfile是由一系列命令和参数构成的脚本，这些命令应用于基础镜像并最终创建一个新的镜像.这里提供一个比较实用的Dockerfile教程(基于nuxt) [使用docker优雅的部署你的nuxtjs项目](https://segmentfault.com/a/1190000010396645)
<br>
````
FROM node:8.2.1
MAINTAINER stark.wang
ENV NODE_ENV=production
ENV HOST 0.0.0.0
RUN mkdir -p /app
COPY . /app
WORKDIR /app
EXPOSE 3000
#If the environment in China build please open the following comments
#如果在中国环境下构建请把下面注释打开
#RUN npm config set registry https://registry.npm.taobao.org
RUN npm install
RUN npm run build
CMD ["npm", "start"]
````
<br>
<br>
有了Dockerfile之后，将Dockerfile 放到项目目录下，然后就可以走上面的生成三连了。
<br>
<br>
这里还是说一下使用过程中出现的问题。在build镜像的时候，因为项目中存在node-sass 和 sass-loader，也不知道是因为网的原因还是怎么的，总是走不通，于是把Dockerfile里面的npm install 和 npm build 换成了手动操作。也就是在跑之前，先得执行一下install和build ，当然依赖已经装了的话，只要build就ok了。
<br>
<br>

