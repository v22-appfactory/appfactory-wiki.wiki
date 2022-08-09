# Overview

## vue-custom-element package
https://www.npmjs.com/package/vue-custom-element

main.js
```javascript
import vueCustomElement from 'vue-custom-element';
...
Vue.use(vueCustomElement);
Vue.customElement('v22-datatable', {
  ...FormDataTable,
  vuetify: new Vuetify({})
});
...
// override sanitize method to allow custom component html elements
Component.prototype.sanitize = function(dirty) {
  if(dirty.includes('<v22-datatable')
    || dirty.includes('historyNewestToOldest')
    || dirty.includes('appfactoryCustomForm')) {
    return dirty;
  }
  return baseSanitize.call(this, dirty, this.options);
};
```
