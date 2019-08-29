1. Express 框架获取http参数的方式<br>
* ## get: 
* eg--http://localhost:3000/users/zqzjs?name=zhaoqize&word=cool&job[st]=web
* req.query.name
* ## post:
* eg--{name:'sheeram'}
* req.body.name

2.Docker 命令<br>
* 杀死所有正在运行的容器：docker kill $(docker ps -a -q)
* 删除所有已经停止的容器：docker rm $(docker ps -a -q)
* 删除所有镜像：docker rmi $(docker images -q)
* 生成镜像 docker build -t name:tag -f Dockerfile .
* 跑镜像 docker run -d -p xx:xx name:tag 
* 保存镜像 docker save -o name name:tag

3.问题与解决
* js .toFixed() 保留2位小数时出错，使用Math.round()替代。
* IE11 在vue 框架下无法记住表单，可用setTimeOut解决。
* v-loading指令在IE浏览器中会出现无法关闭的情况，emmmmm～首先，不能在组件标签上使用v-loading,鬼知道他的根节点是怎么渲染的。然后
* 就是把v-loading放在组件中，这样就能规避问题。
* new Date('2019-01-01') 在IE中会无法显示，换成 '2019/01/01'就行了。做项目的时候提前封装好转换函数 replace(/-/g, '/');
* IE走的是attachEvent， 其他用的是addlistener
* vue过滤器要是带参数的话，那页面内所有该过滤器都得加上～ 例：dateFilter(value,params1,params2,....),否则会报未定义过滤器
* Element表单，如果带required，并且输入框绑定初始值为null，则会在初始化的时候触发验证，改一下，换成空字符串就行。
* Restful竟然会因为网络防火墙的配置问题导致put被405。嗯，这时候可以找网管，或者用patch。
* Nuxt 坑真的很多，强烈建议使用vue-cli
* Nuxt 在用户退出系统的时候刷新一下页面，或者清空vuex，否则，如果有些时候会因为在开发过程中，无脑使用vuex,而导致串号问题。别问我是怎么知道的：）。
* Nuxt @auth组件好用的很，就是要考虑用户登入登出时的状态更新
* Nuxt 如果使用服务端渲染的话，vuex会存在页面上，并且怎么刷新都不行。解决的话，一是使用 mode:'spa',二是给vuex加密。
* vue 在组件使用props传值的时候，如果在父组件改变props，props并不一定能响应成功。
  1. 对象如果暴力赋值：this.obj = this.obj1;是不会相应的，得改成 this.obj.name = this.obj1.name
  2. 基本类型如 boolean 如果使用 this.flag = !this.flag 也不能成功，真搞笑啊，得换成 this.flag = false;
  3. 如果自组件内有对应props的监听，且该props依旧是object。当父组件的值发生变化时，如果要让自组件能监听到，则props需要用computed做转换，或者 :example = '{...obj}'
