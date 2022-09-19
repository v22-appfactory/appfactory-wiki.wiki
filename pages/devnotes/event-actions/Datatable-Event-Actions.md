# Overview
Query results are displayed in a datatable.  A row is displayed for each record.  Edit and delete actions may or may not
be availble for the records.  If available action icons are displayed on the row and allow the user to either edit or 
delete the record.

Datatables are displayed in both Administration and Formio screens.  The datatable properties are used for defining
some of the configuration and event handling.
```javascript
  props: {
    formTitle: String,
    headers: Array,
    items: Array,
    deleteItem: Function,
    promptColumn: String,
    actions: {
      type: Object,
      default: () => ({ edit: true, delete: true })
    },
```
* The __*actions*__  property determines whether the edit and delete action icons are shown for each row.
* The __*deleteItem*__ property provides the Function to call in the host page for delete event handling after the user
confirms the delete in a modal dialog.   
* Edit actions are handled differently.  When a user clicks the edit icon for a row a 'edit-item' event is fired to be 
handled by the host page.  How this processing is provided varies between native Vue components and Formio components.   

The DataTable component fires/emits the event when the edit icon is clicked:
```javascript
    <td v-if="showActions()">
      <v-icon v-if="actions.edit" small class="mr-2" @click="$emit('edit-item', item)">edit</v-icon>
      <v-icon v-if="actions.delete" small @click="handleDelete(item)">delete</v-icon>
    </td>
```
### Native Vue Host Components
Native Vue host components such as the Administration screens contain the DataTable.vue component directly and set the
edit handler when configuring the datatable component.  The __editItem__ method is defined in the page.
```javascript
    <maintdatatable
      ref="dataTable"
      formTitle="Application Pages"
      v-bind="{headers, items, deleteItem, submitItem, promptColumn}"
      v-on:edit-item="editItem"
    ></maintdatatable>
```
### Formio Host Components
The Formio datatable component uses a wrapper component FormDataTable.vue which re-fire both the edit and delete events
to the host page.  
```javascript
    editItem(item) {
      this.editedIndex = this.items.indexOf(item);
      this.editedItem = Object.assign({}, item);
      bus.$emit('edit-item', item);
    },

    deleteItem(item) {
      // eslint-disable-next-line no-alert, no-restricted-globals
      const ret = confirm('Are you sure you want to delete this item?');
      if (ret) {
        bus.$emit('delete-item', item);
      }
    }
```

The host page such as the Application.vue then contain handlers for the edit and delete events.  The delete action is
handled by the containing page.  In the case of the edit event handler this is done by navigating to a new page for 
editing the record.  The navigation action is defined in a __formeventactions__ record.  The edit/navigate event/action
records provide JSON to define the router path that should be navigated to when the 'edit-item' event is fired.
```javascript
{"path": "/apps/10/95"}
```

## Configuring Display and Handling of Actions
As described above, configuring whether the DataTable component shows the action icons in the results rows is done by
setting the __*actions*__ property for the datatable component.  This is handled differently based on the host page.
### Administration Screens
Administration screens always show the edit/delete actions in the datatable results and simply use the DataTable.vue 
default property which sets the flags to true:
```javascript
    actions: {
      type: Object,
      default: () => ({ edit: true, delete: true })
    },
```
### Formio Datatable Component
Displaying the edit/delete action icons is done in the FormBuilder when configuring the datatable component using the
'Display' tab of the component.   
[[/images/custom-components/hide-action-display-tab.png|Hide Actions on Display Tab]]
As described above the hosting page then provides the edit and delete handlers.  The edit handler first saves the 
record data to the application store and then uses a formeventactions record for the page to handle navigation to the 
page where the record will be edited.

### Ad Hoc Reports


