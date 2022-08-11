# Overview
The DebugComponent is a custom component that was created to act as a guideline for adding custom components.  The steps
taken to create it and add it to Formio are described here.

## Create the Module
Create a module DebugComponent.js in src/components/debugcomponent.  
* Extend a Formio component.
* Register the component with Formio
```javascript
class DebugComponent extends FieldComponent {
  constructor(component, options, data) {
    super(component, options, data);
  }
  ...
}

Formio.registerComponent('debugcomponent', DebugComponent);
```
## Add to FormBuilder
* Add the schema and builderInfo attributes
```javascript
  static schema() {
    return FieldComponent.schema({
      type: 'debugcomponent'
    });
  }

  static builderInfo = {
    title: 'Debug Component',
    group: 'basic',
    icon: 'list-alt',
    weight: 70,
    documentation: 'http://help.form.io/userguide/#table',
    schema: DebugComponent.schema()
  };
```
* In App.vue add a require statement to cause the module to be executed and register
```javascript
const DebugComponent = require('./components/debugcomponent/DebugComponent.js');
````

## Component Dialog API Tab

Notes ==============================================================     
Base.js
```javascript
const _BaseEdit5 = require('./editForm/Base.edit.api');
...
BaseComponent.api = function () {
  return {
    label: 'API',
    key: 'api',
    weight: 30,
    components: _BaseEdit6.default
  };
};
```
Base.edit.api.js

```javascript
// update formio components to use app factory API tab
_2.default.init = function() {
  // console.log('------------------> init');
  if (!initialized) {

    for (const func in this) {
      if (typeof (this[func]) === 'function' && func !== 'init') {

        if(func === 'htmlelement') {
          _2.default[func].editForm = htmlForm;
        }

        functionPool[func] = this[func].editForm;
        (function() {
          const functionName = func;
          _2.default[functionName].editForm = function() {
              const args = [].splice.call(arguments, 0);
              const tmp = functionPool[functionName].apply(this, args);
              console.log(`*** type: ${this.type}`);
              if(this.type !== 'htmlelement') {
                // TODO: find the correct tab to replace
                // find API tab and replace it with application version
                const pos = _.findIndex(tmp.components[0].components, it => it.key === 'api');
                tmp.components[0].components.splice(pos, 1,
                  {
                    label: 'API',
                    key: 'api',
                    weight: 30,
                    components: _BaseEdit6.default,
                  },
                );
              }
              return tmp;
          };
        })();
      }
    }
    initialized = true;
  }
};
```

## Form Builder Component List
```javascript
  static builderInfo = {
    title: 'Data Table',
    group: 'basic',
    icon: 'fa fa-stop',
    documentation: 'http://help.form.io/userguide/#customcomponent',
    weight: 110,
    schema: this.schema(),
  };
```
