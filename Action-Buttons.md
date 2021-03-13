***
### <u>/!\\</u> Action Buttons are still is the early stages of development and testing. A public preview is not currently available. [Contact us](https://www.magnetismsolutions.com/contact-us) for more information.
***
# Contents
* [Overview](#overview)
* [Installation](#installation)
* [Sample Data](#sample-data)
* [Entities](#entities)
	* [Action Buttons](#action-buttons)
	* [Dialogs](#dialogs)
	* [Dialog Fields](#dialog-fields)
	* [Dialog Buttons](#dialog-buttons)
	* [Dialog Actions](#dialog-actions)
		* [Flow URL](#flow-url)
		* [Child Dialog](#child-dialog)
		* [JavaScript Function](#javascript-function)
	* [Dialog Conditions](#dialog-conditions)
* [Advanced Functions](#advanced-functions)
	* [triggerActionButton](#triggeractionbutton)
	* [triggerDialog](#triggeractionbutton)
	* [triggerHttpFlow](#triggerhttpflow)

# Overview
Action Buttons give super users and non-developers (and also developers) an easy way to build custom buttons and logic in Dynamics 365 without having to add and configure command bar buttons manually, and without having to write any code.

![](https://user-images.githubusercontent.com/14048382/110227908-d2325000-7f61-11eb-80c3-674c98887625.png)

Action Buttons can be run by users from the 'Actions' flyout menu added to any entity forms or views where an activated Action Button has been added.

![](https://user-images.githubusercontent.com/14048382/110228057-f5a9ca80-7f62-11eb-9f60-1d86c62bb0dd.png)

Inspired by the old (now deprecated) 'Dialog' processes which gave users the ability to create simple or complex wizards using a 'workflow-like' editor.

![](https://user-images.githubusercontent.com/14048382/110230421-b042c880-7f75-11eb-86ff-b153c4ddf536.png)

Each Action Button has a set of actions that will be executed when a user clicks the button. Each action can specify conditions, allowing you to create custom validation and branching within your process. 

![](https://user-images.githubusercontent.com/14048382/110228409-c6488d00-7f65-11eb-9d8a-a2ee719bd967.png)

Actions can include displaying a dialog, which you can fully customise to include fields and buttons with further actions. Dialogs can be chained together to create a wizard or branching pages. Inputs will be passed through between pages, allowing you to easily create Back/Next buttons between pages.

![](https://user-images.githubusercontent.com/14048382/110228233-60a7d100-7f64-11eb-8be4-28dc09dabf4e.png)

Or you can trigger a Power Automate Cloud Flow to perform custom logic at the end of your process, passing through any inputs and context information collected during the process. 

Developers can also make use of the JavaScript Function actions to do more advanced logic, while still benefiting from the Action Buttons and Dialogs to create the user interface.

# Installation
[Placeholder]

# Sample Data
[Placeholder]

# Entities
## Action Buttons
[Placeholder]

## Dialogs
[Placeholder]

## Dialog Fields
[Placeholder]

## Dialog Buttons
[Placeholder]

## Dialog Actions
[Placeholder]

### Flow URL
[Placeholder]

### Child Dialog
[Placeholder]

### JavaScript Function
[Placeholder]

## Dialog Conditions
[Placeholder]

# Advanced Functions
These functions are used internally when an action button or dialog button is clicked, and are made available externally as well for developers to call these steps manually. These can be used in the 'JavaScript Function' callback from an action button or dialog. These can also be used anywhere else in your solution by adding a reference to ```mag_/js/dialog.js```. A reference will also need to be added for ```mag_/js/alert.js``` if an action button wasn't clicked prior, and your action button has a child dialog action. Both of these libraries are automatically loaded when an action button is clicked from the Actions flyout menu.

## triggerActionButton
Use this function to manually trigger an action button from custom code. The action button triggered does not have to be activated, allowing you to hide the action button from the default 'Actions' flyout menu.
```javascript
DialogBuilder.triggerActionButton(actionButtonId, entityName, entityIds, formContext)
```
### Parameters
**actionButtonId**
* **Type: String.** The GUID of the Action Button record to trigger. This should be abtained dynamically unless the Action Button GUID's are maintained between environments (recommended).
```javascript
"15b1c1b4-767a-eb11-a812-000d3ac89545"
```
**entityName**
* **Type: String.** (Optional) The entity schema name of the selected record(s) the action button is being triggered for. If not specified, the action button will be triggered as if it has no selected records.
```javascript
"account"
```
**entityIds**
* **Type: Array of Strings.** (Optional) The GUID's of the selected record(s) the action button is being triggered for. If not specified, the action button will be triggered as if it has no selected records.
```javascript
["05bb87a6-e2fe-462c-aa8b-0a11757e9eec", "386a35d4-e11d-4ad9-889c-ac3794634602"]
```
**formContext**
* **Type: Object.** (Optional) The formContext obtained from the form or view. Used to automatically refresh the form/view after a cloud flow has been triggered.
```javascript
executionContext.getFormContext()
```

### Example
The following code sample triggers the 'Update Account Details' action button for the opened account record (i.e. from the form).
```javascript
var formContext = executionContext.getFormContext();
var actionButtonId = "15b1c1b4-767a-eb11-a812-000d3ac89545"; // Update Account Details
var entityName = "account";
var entityId = formContext.data.entity.getId(); // Current record

DialogBuilder.triggerActionButton(actionButtonId, entityName, [entityIds], formContext);
```
## triggerDialog
Use this function to manually trigger a dialog from custom code. This can be used independenly from an action button, allowing you to call directly into a dialog from anywhere.

```javascript
DialogBuilder.triggerDialog(dialogId, entityName, entityIds, entityObj, responseObj, formContext)
```
### Parameters
**dialogId**
* **Type: String.** The GUID of the Dialog record to trigger. This should be abtained dynamically unless the Dialog GUID's are maintained between environments (recommended).
```javascript
"3bc21c4b-5c76-eb11-a812-000d3ac8b885"
```
**entityName**
* **Type: String.** (Optional) The entity schema name of the selected record(s) the dialog is being triggered for. If not specified, the dialog will be triggered as if it has no selected records.
```javascript
"account"
```
**entityIds**
* **Type: Array of Strings.** (Optional) The GUID's of the selected record(s) the dialog is being triggered for. If not specified, the dialog will be triggered as if it has no selected records.
```javascript
["05bb87a6-e2fe-462c-aa8b-0a11757e9eec", "386a35d4-e11d-4ad9-889c-ac3794634602"]
```
**entityObj**
* **Type: Object.** (Optional) The WebApi result for the selected record. This is used when dialog fields have default values from the record using ```{{fieldname}}```. The object structure typically has the field schema name as the key, and the field value as the value. Lookups use ```_fieldname_value``` etc.
```javascript
{
    accountid: "05bb87a6-e2fe-462c-aa8b-0a11757e9eec",
    name: "Frosty's",
    telephone1: "555-1234"
}
```
**responseObj**
* **Type: Object.** (Optional) The object passed between dialogs, and sent to the Cloud Flow at the end of the process. Contains all the inputs from the process, including the ```_entitytype``` and ```_entityids```. Can also be used to pass through default values for dialog fields, or to pass through additional values to the flow at the end of the process.
```javascript
{
    firstname: "Paul", // Default value on dialog
    extrametadata: 123456 // Extra value to send to flow
}
```
**formContext**
* **Type: Object.** (Optional) The formContext obtained from the form or view. Used to automatically refresh the form/view after a cloud flow has been triggered.
```javascript
executionContext.getFormContext()
```

### Example
The following code sample triggers the 'Quick Add Contact' dialog for the opened account record (i.e. from the form), and sets the default value of the firstname dialog field to 'Paul'.
```javascript
var formContext = executionContext.getFormContext();
var dialogId= "3bc21c4b-5c76-eb11-a812-000d3ac8b885"; // Quick Add Contact
var entityName = "account";
var entityId = formContext.data.entity.getId(); // Current record
var entityObj = await Xrm.WebApi.retrieveRecord(entityName, entityId);
var responseObj = { firstname: "Paul" };

DialogBuilder.triggerDialog(dialogId, entityName, [entityIds], entityObj, responseObj, formContext);
```

## triggerHttpFlow
Use this function to manually trigger a Power Automate HTTP Flow from custom code. This can be used independenly from an action button, allowing you to call directly into a flow from anywhere, and get the response.

```javascript
DialogBuilder.triggerHttpFlow(flowUrl, responseObj, formContext, successCallback, errorCallback)
```