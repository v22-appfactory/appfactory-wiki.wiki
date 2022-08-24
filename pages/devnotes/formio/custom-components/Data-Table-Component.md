# Overview
The DataTable.vue component is used in Vue pages and Formio forms.  The datatable provides common functionality that is
used in application forms and administrative pages:
* Data Label - a label for the data being displayed
* Export - selection of how to export the data
* Search Column - how to specify what column of the data should be searched
* Search - entry of the text to use in a search of the data
* Headers - the column headers of the data columns
* Rows - the result data rows
* Rows per page - how many rows to show
* Rows shown - what rows of displayed of the total rows
* Paging - first page, previous page, next page, and last page icons for navigating the results

__*TODO:*__ More information about the 3 pieces and how they contribute to the re-use of the Vue component in the 
different environments.
The DataTable component has three pieces that handle how it is reused:
* /src/views/FormDataTable.vue - Vue wrapper that interfaces with Vue and renders the Vue component in the HTML element
* /src/views/component/DataTable.vue - The Vue custom component that uses the Vuetify v-data-table element
* /src/components/datatable/DataTableComponent.js - The Formio custom component that extends Component and renders the 
HTML element

__*TODO:*__  Diagram the components


## vue-custom-element package
The [vue-custom-element](https://www.npmjs.com/package/vue-custom-element "vue-custom-element") package allows a Vue 
custom component to be used in HTML which is what is required for a Formio custom component.  Basically a wrapper is 
provided for the Vue custom component so that it can be an HTML element which can exist in a Formio form.    

>Vue-custom-element is a tiny wrapper around Vue components. It provides a seamless way to use Vue components in HTML, 
plain JavaScript, Vue, React, Angular etc., without manually initialising Vue. It's using power of Web Components' 
Custom Elements.    
> 
>Works with    
>Vue 0.12.x, 1.x and 2.x    
>Small - 2.7 kb min+gzip, optional polyfill - 5 kb min+gzip


## FormDataTable.vue
## DataTable.vue
## DataTableComponent.js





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
