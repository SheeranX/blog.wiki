## 1.Nuxt+elementUi+vue-i18n 国际化
* 首页需要下载 对应版本的 vue-i18n 不同版本兼容性不同，使用方式也不同；
* 具体可参看ele官方国际化说明，此处用的是8.x
* plugin中配置 i8n.js，需要引入vue-i18n,element-ui/lib/locale 和 message(后续)，如下
````
import Vue from 'vue';
import VueI18n from 'vue-i18n';
import locale from 'element-ui/lib/locale';
import messages from '../locales';

Vue.use(VueI18n);

export default ({ app, store }) => {
  app.i18n = new VueI18n({
    locale: store.state['i18n'].locale,
    fallbackLocale: 'en',
    messages: messages
  });
  locale.i18n((key, value) => app.i18n.t(key, value));
};
````
* 下面是message配置，新建locale文件夹用于存放语言信息，lang中放 zh.js & en.js ，zh代码如下,en同理：
```` 
import zhLocale from 'element-ui/lib/locale/lang/zh-CN';
const zh = {
  ...zhLocale,
  'index': {
    'title': '个人首页',
    'factory': {
      'title': '大坝详情',
      'baseInfo': {
        'Capacity': '库容',
        'Type': '坝型',
        'Height': '坝高',
        'Completion': '竣工时间',
        'Equipment': '装机',
        'Time': '蓄水时间',
        'Province': '省份',
        'Level': '工程等别',
        'Unit': '主管单位',
        'Operation': '运行单位'
      },
      'bar': {
        'a': '监控',
        'b': '监测',
        'c': '隐患'
      }
    }
  },
  'select': '请选择'
};

export default zh;
````
* 然后locale下的index.js 用于配置输出：
````
import en from './lang/en';
import zh from './lang/zh';
export default {
  en,
  zh
};
````
* 最后是中间件的配置，需在middle下新建文件，此处没用到路由参数，直接通过浏览器语言判断：
````
export default function ({ isHMR, app, store, error }) {
  const defaultLocale = app.i18n.fallbackLocale;
  if (isHMR) return;
  const locale = store.state['i18n'].locale || defaultLocale;
  if (store.state['i18n'].locales.indexOf(locale) === -1) {
    return error({ message: 'This page could not be found.', status: 404 });
  }
  // store.commit('SET_LANG', store.state['i18n'].locale);
  app.i18n.locale = store.state['i18n'].locale;
}
````
* 以上配置需要被nuxt引用
````
plugins: [
    '~/plugins/i18n.js',
  ],
  router: {
    middleware: ['i18n']
  },
````
* 接下来是在页面中使用，根据语言的配置规则来就行
````
 {{$t('index["factory"].title')}} 
````
* 对于store的配置，可根据需求来，此处是根据浏览器判断的所以直接在登陆的时候通过navigator判断语言环境并设置语言了。
* ps: 注意 navigator.language的浏览器兼容性
* 在实际实用过程中，会遇到传入到数组，或者在data中初始化的值切换国际化后无法更新的情况
* 可根据业务逻辑需要使用 watch和computed解决
* 对于大型项目的国际化，可参考如下流程：
*  1. 以模块为单位划分国际化字段 （'module.name.props'）写进excel，由后台转成js
*  2. 整理出所有字段并去重，提取公共部分，特别注意中文字段的拆分翻译，这样可以减少js文件体积
*  3. 页面字段根据excel翻译
*  4. 测试
* 注意⚠️：vue-i8n版本太低会导致页面卡顿
***
以上--