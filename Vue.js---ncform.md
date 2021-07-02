# vue project 만들기
```
vue create xxx
manual setting으로 vuex, vue-router를 선택해 추가한다.
cd xxx; yarn serve
```

## ncform 추가
```
yarn add @ncform/ncform @ncform/ncform-common @ncform/ncform-theme-elementui element-ui axios
```

## index.js에서 import해주면 준비 끝
```js
import vueNcform from "@ncform/ncform";
import Element from "element-ui";
import "element-ui/lib/theme-chalk/index.css";

Vue.use(Element);
Vue.use(vueNcform, {lang: "en"});
window.$http = Vue.prototype.$http = axios;
```