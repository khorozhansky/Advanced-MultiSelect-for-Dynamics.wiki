1. If you deleted a "Dummy Saving Attribute" which is still in use in some existing "Item Set Configuration", then you may observe this error when you open that "Item Set Configuration" record:  

![image](Images/KnownIssue_RemovingAttributet.png)

In this case simply delete the Item Set Configuration record and create a new one as needed.
General recommendation would be to delete corresponding "Item Set Configuration" record before you remove any used "Dummy Saving" attributes, relationships or entities from the customization. 

***

2. In case you decided to uninstall _base solution_, but still have some "Item Set Configuration" defined or some multi-select controls embedded on a form, you may face this error:

![image](Images/KnownIssue_CannotDeleteComponent.png)

To resolve this, firstly remove all "Item Set Configuration" records and remove all multi-select controls from forms (_see also item 3 below_), and then uninstall the solution.

***

3. Removing multi-select controls from forms.

In the current version, you are able add multi-select control on a form automatically using wizard, however in case you delete an "Item Set Configuration" record, the system does not remove related control(s) from form(s) automatically.
If you have some multi-select control embedded on a form, and you decided to delete a "Item Set Configuration" related to it, you will have to delete the control on form(s) manually via standard form editor. 
In order to do this, delete the whole section where the control is placed (the section actually contains only web resource and hidden "Dummy Saving Attribute" field.

![image](Images/KnownIssue_DeleteControlManually.png)
