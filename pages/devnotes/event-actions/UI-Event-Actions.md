UI Event / Actions are based on three tables:
* events - The UI events that are supported
  * add - Add a record.
  * edit - Edit a record.
  * delete - Delete a record.
  * load - Load a page.
  * submit - Submit form; insert or update a record.
  * goto - Simple navigation to another page.
  * gotoDataItem - Save a specified data element for editing and navigate to another page.
  * loadeditcomplete - Action to take after a loadedit or loaddetail have completed.
* actions - The actions that can be taken when the event occurs
  * navigate - Navigate to a different page.
  * clear - Clear the form; often paired with a submit event.
  * update - This was probably included to update the screen, but it is currently not used.
  * query - Perform a query.
  * loadedit - Load a form with a record so that it can be edited.
  * loaddetail - Retrieves a record and then loads the form with a record so that it can be edited.
  * userattachments - Retrieves a list of attachments and sets the attachment data in the form.
  * relatedrecord - Retrieves a related record and then loads the data retrieved.
  * reloadresource - This action is intended to reload resources (select options).    
__NOTE:__ This may not have any impact since this can be set in a formio form
  * filteredquery - Performs a "filtered" query and sets the form data with the result.  The query is basically a custom query that can use field/column values in the search.
* formeventactions - The table that defines the pageform/event/action or "page actions"

Event/Action pairings are defined for a page form.  Records are created in the administration page 
[Form Actions Maintenance](Form-Actions "Form Actions Maintenance").  When a page is selected a request is made to the
services back-end to return the pageform JSON that renders the page's form.  As a part of the request an array of page
actions are returned.  When the user performs a gesture that results in an event firing the event is sent to the event 
handler defined for the event.  Event handlers that use a 'page action' look for a __formeventactions__ record defined
for the pageform/event/action and, if found, use the page action to execute the action.


## adhocqueryid
__*TBD*__

## actiondata
__*TBD*__

