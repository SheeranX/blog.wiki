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
------------------------------------------分割线-------------------------------------------------------  
随着项目组后台从Spring boot 转 Spring Cloud，因为测试和线上的api地址不同，我们需要每次都打两个docker镜像，分别发布run两个镜像，这将消耗大量的时间，那么有什么办法可以解决呢？答案是肯定的。  
首先，我们的项目拆分成了多个微服务，这就需要动态配置服务地址，之前的地址只有一个改起来方便，现在多了就会耗很多时间，人的青春这么宝贵，怎么可以浪费在这种没有意义的体力劳动上。于是在看了官方文档后，我使用** process.env.BASE_URL**来解决地址的问题，当然这里需要安装一个叫 **cross-env** 的插件，以下是 package.json 和 nuxt.config.js的配置
````
1. package.json:
 "scripts": {
    "dev": "cross-env BASE_URL=http://url-dev/ NODE_ENV=development nuxt",
    "build": "cross-env BASE_URL=http://url-prod/ NODE_ENV=production nuxt build",
    "start": "cross-env BASE_URL=http://url-prod/ NODE_ENV=production nuxt start",
    "test": "cross-env BASE_URL=http://url-test/ NODE_ENV=production nuxt start",
    "generate": "nuxt generate",
    "lint": "eslint --ext .js,.vue --ignore-path .gitignore .",
    "precommit": "npm run lint",
    "storybook": "start-storybook -p 9001 -c .storybook"
  }
2. nuxt.config.js:
  env: {
    BASE_URL: process.env.BASE_URL
  },
  proxy: [
    [
      '/microuaa',
      {
        target: process.env.BASE_URL,
        headers: {
          Origin: process.env.BASE_URL,
          Connection: 'keep-alive'
        }
      }
    ],
    [
      '/microDamGateway',
      {
        target: process.env.BASE_URL,
        headers: {
          Origin: process.env.BASE_URL,
          Connection: 'keep-alive'
        },
        pathRewrite: {'^/microDamGateway': '/'}
      }
    ],
    [
      '/microdamservice',
      {
        target: process.env.BASE_URL,
        headers: {
          Origin: process.env.BASE_URL,
          Connection: 'keep-alive'
        }
      }
    ],
    [
      '/dam-api',
      {
        target: process.env.BASE_URL,
        headers: {
          Origin: process.env.BASE_URL,
          Connection: 'keep-alive'
        }
      }
    ],
    [
      '/microdamcodeservice',
      {
        target: process.env.BASE_URL,
        headers: {
          Origin: process.env.BASE_URL,
          Connection: 'keep-alive'
        }
      }
    ],
    `${process.env.BASE_URL}/files/**`
  ]
````
做完以上配置后，已经完成了一大半任务了，那么要如何做到用两个指令就可以运行同一个docker呢，可以看到Dockfile里面有一个命令：  
**CMD ["npm", "start"]**
Dockerfile指令介绍里有个叫做ENTERYPOINT的东西，可以通过指令往里面传参，于是在Dockerfile里新增了以下两行代码：  
````
ENV PARAMS=""
CMD ["npm $PARAMS"]
````
然后在打完镜像之后，输入 **docker run -d -p xx:xx name:ver -e PARAMS = 'start'**,意料之中结果发生了，镜像没跑成功，于是在面向百度编程了一波后，在后台大神的提醒下改成CMD ["sh","-c","npm $PARAMS"]， 再次输入run命令， 成了。至于为什么这么写才能跑，咱也不清楚，咱也没问明白，网上关于CMD指令的介绍，有提到 CMD [ "sh", "-c", "echo $HOME" ]，就套进去试了一下。到此一个完整的docker使用过程就写完了，你以为这样就真的结束了？ No! 如果服务器宕机了，重启了，你又回老家结婚了怎么办？难不成还要远程一下？万能的docker还提供了对镜像的重启设置。如下：  
````
对镜像重启设置：docker restart imageid

在运行docker容器时可以加如下参数来保证每次docker服务重启后容器也自动重启：
docker run ****** --restart=always

如果已经启动了则可以使用如下命令：
docker update --restart=always <CONTAINER ID>
````