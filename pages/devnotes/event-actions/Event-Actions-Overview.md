# Event Actions Overview
Event Actions provide a way to take an action when an event occurs.  The User Interface (UI) events are generally fired
when the user provides some form of input.  The server actions are taken when requests are made to the services back-end
and allow for actions to be taken in addition to the response to the request.  The sections below describe these action
pairings in more detail.


## UI or Browser Event/Actions
The UI events are fired based on a user behavior in a formio form and are handled by the UI page.  The event fired is 
defined in a component and generally result from a click of a button or link.  The component can either be a formio
component of a custom such as the DataTable.vue.

### Formio Components
The event to fire is defined in the component Display tab.  This screen capture shows a 'Clear' button definition for
a custom event 'clearConditonal' to be fired when the button is clicked:    
[[/images/event-actions/button-display-tab.png|Button Component dislay tab event / actions]]

The event is mapped with a handler in the formio form using the *v-on:event="handler""* attribute.  The 
'clearConditional' event will call the __clearConditional__ method in the page script:

```javascript
    <formio
      ref="appForm"
      class="formioForm"
      v-if="showForm"
      :form="formComponents"
      :url="serverUrl"
      :options="{noAlerts: true, icons: 'fontawesome'}"
      v-on:submit="onSubmitMethod"
      v-on:render="formRendered"
      v-on:clear="clear"
      v-on:clearConditional="clearConditional"
      v-on:clearEditable="clearEditable"
      v-on:goto="goto"
      v-on:gotoDataItem="gotoDataItem"
      v-on:removeAttachment="removeAttachment"
      v-on:edit="editHandler"
      v-on:resourceLoaded="resourceLoaded"
    />
```
The handler is a method in the VUE script which performs a defined action.  Simple actions such as 'clear' will perform
a simple action such as clearing the form.  Other events such as 'goto' require a __formeventactions__ record for the
form/event/action which defines the action that will be taken.

[UI Event/Actions](UI-Event-Actions "UI Event/Actions")
     
## Server Actions
__*TBD*__  

[Server or URL Actions](Server-Requests "Server or URL Actions") 
