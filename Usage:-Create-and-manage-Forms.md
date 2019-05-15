![](https://user-images.githubusercontent.com/18533793/57571415-8b7f7780-7416-11e9-8dfd-ee4cc67b80d6.png)

### 1. click "Form list" tab:
![](https://user-images.githubusercontent.com/18533793/57584568-acfb6480-74e5-11e9-95d6-390d2ad33da7.png)

### 2. click "New form":
![](https://user-images.githubusercontent.com/18533793/57586336-39655180-74fd-11e9-99c6-fbfea50c7d1c.png)
<table>
<tbody>
<tr>
<td>Field name</td>
<td>Description</td>
<td>Is required?</td>
</tr>
<tr>
<td>Form name</td>
<td>The name of the form.Will not appear on the form itself.</td>
<td>yes</td>
</tr>
<tr>
<td>Form title</td>
<td>
<p>The title of the form.</p>
<p>Define the title for your HTML form document (added to &lt;title&gt; tag).</p>
</td>
<td>yes</td>
</tr>
<tr>
<td>Publish type</td>
<td>
Accessibility to form:<strong><em> Public</em> </strong>or <strong><em>Users group</em></strong>.<br>
If you select "<strong><em>Users group</em></strong>", an additional field will be added ("Groups") that is required to select the group, which is allowed to access.<br> If you select "Public" then anyone can see and fill in the form.
</td>
<td>yes</td>
</tr>
<tr>
<td>Form managers</td>
<td>Users who are authorized to manage the form. If it is empty and you <em>set Administrator Users As Default Form Manager</em> in the "Settings" then the administrator users will be the managers of this form.</td>
<td>no</td>
</tr>
<tr>
<td>Status</td>
<td>The status of the form:<strong><em> Published</em> </strong>or <em><strong>Unpublished</strong>. </em>When you create the form record on the first time, you can not change the status, but only after saving.</td>
<td>no</td>
</tr>
<tr>
<td>Note</td>
<td>Comments or description on the form. Will not appear on the form itself.</td>
<td>no</td>
</tr>
</tbody>
</table>
* After you've finished filling in the fields, click "Save".

### 3.Update Form
![](https://user-images.githubusercontent.com/18533793/57584570-acfb6480-74e5-11e9-868f-58d07e04d90a.png)
* **Click "Details"**.
![](https://user-images.githubusercontent.com/18533793/57584571-ad93fb00-74e5-11e9-845f-5ffd8020692b.png)
* In this window, you can change/update the data of the form.
* For status, if you have not yet created the form itself (Template), the form can not be published. To do so, see next step.
### 4.Create Form Template (Form builder window)
* To create the form template, in the "Form Template" row (In the previous picture), click the "Edit" button.
![](https://user-images.githubusercontent.com/18533793/57584572-ad93fb00-74e5-11e9-9f5f-c1328872fef4.png)
* In this window you actually build the form itself.
* This is [jQuery formBuilder](https://formbuilder.online/) plugin for drag and drop form creation.
* [Controls](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls):
  - [header](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-header)
  - [text](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-text)
  - [textarea](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-textarea)
  - [paragraph](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-paragraph)
  - [select](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-select)
  - [checkbox-group](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-checkbox-group)
  - [radio-group](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-radio-group)
  - [file](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-file)
  - [date](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-date)
  - [number](https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-number)
* Action Buttons:
![](https://user-images.githubusercontent.com/18533793/57635698-56a72800-75b0-11e9-9a5c-b95ada30be4a.png)
  - Clear - Removes all fields you've added.
  - Save - Saves the form template you've created.
  - Preview - Displays (popup) a form preview.
  - Close - close the Form builder window.
* For example:
![](https://user-images.githubusercontent.com/18533793/57773832-9fcab980-7721-11e9-8b6e-ba17c14fe941.png)

* The Preview:
![](https://user-images.githubusercontent.com/18533793/57773834-9fcab980-7721-11e9-9d83-78b4c202404a.png)

* After you've finished building the form template, click "Save" on the Action Buttons.

### 5. Publication of the form
* After you've built the form template (in the previous step), you can now publish the form by selecting "Published" in the status row ("Update" window, [step 3](https://github.com/meshesha/SimplePhpFormBuilder/wiki/Usage:-Create-and-manage-Forms#3update-form)).
* And click "Save".
* Click the "Details" button again (as in step 3). Below the "Status" row will be a table and a link to the form page itself (["Web form"](https://github.com/meshesha/SimplePhpFormBuilder/wiki/Usage:Published-Form-page)) and a link to the form's management page (["Admin web form"](https://github.com/meshesha/SimplePhpFormBuilder/wiki/Usage:Form-Manager-Page)):
![](https://user-images.githubusercontent.com/18533793/57584575-ae2c9180-74e5-11e9-97f0-97193c9d45ad.png)

* _**Very important**_: To edit the form template, you must change the status to "unpublished" and save. Then the "Edit" button will be available. Can not edit while the form is in "Published" status.