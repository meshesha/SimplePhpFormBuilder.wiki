<a href="https://user-images.githubusercontent.com/18533793/57779863-ad873b80-772f-11e9-9eed-cb49bb396352.png"><img src="https://user-images.githubusercontent.com/18533793/57779863-ad873b80-772f-11e9-9eed-cb49bb396352.png"  height="400" /></a>
### This page manages all data submitted from the form.
To access the form's management page, There are two ways:
1. [From the Administration system page](https://github.com/meshesha/SimplePhpFormBuilder/wiki/Usage:Form-Manager-Page#1-access-from-the-administration-system-page).
2. [Using a link](https://github.com/meshesha/SimplePhpFormBuilder/wiki/Usage:Form-Manager-Page#2-access-by-using-a-link).
## Description:
![](https://user-images.githubusercontent.com/18533793/57783736-538a7400-7737-11e9-9d4f-0188c595bdd3.png)
<table>
<tbody>
<tr>
<td style="text-align: center;"><strong>Name</strong></td>
<td style="text-align: center;"><strong>Description</strong></td>
</tr>
<tr>
<td>User menu</td>
<td>containing login user info and Logout button.</td>
</tr>
<tr>
<td>submitted data table</td>
<td>table containing submitted data.</td>
</tr>
<tr>
<td>main action buttons</td>
<td>
<p>"<strong>Delete all selecte</strong>" button - enable you to delete all checked rows and it's data.</p>
<p>"<strong>Hide/show colums</strong>" button - enable you to hide or show colums of the table.</p>
<p>"<strong>xlsx</strong>" button - enable you to export all table data to xlsx file (visible columns only).</p>
<p>"<strong>Copy</strong>" button - enable you to copy all table data to clipboard (visible columns only) and then you can to paste it to any text editor program (notepad, excel, ms-word,&nbsp;etc. )</p>
</td>
</tr>
<tr>
<td>submitted data action buttons</td>
<td>
<p>"<strong>Details</strong>" button - enable you to displays all data in form configuration.<br />If the form has a file upload field, then a file table and a link to uploaded files will appear in this window.<br />The form can not be edited in this window.</p>
<p>"<strong>Delete</strong>" button - enable you to delete the row and it's data.</p>
</td>
</tr>
<tr>
<td>Search input box</td>
<td>Enable you to serach data in table.</td>
</tr>
</tbody>
</table>
## Submitted data Details
<a href="https://user-images.githubusercontent.com/18533793/57783735-52f1dd80-7737-11e9-94f6-797483760b80.png"><img src="https://user-images.githubusercontent.com/18533793/57783735-52f1dd80-7737-11e9-94f6-797483760b80.png" height="300" /></a><br>

***

## 1. Access from the Administration system page:
1. go to SimplePhpFormBuilder admin page (login if needed) and click the "form list" tab.
2. In the row of your form click the "Details" button.
3. Below the "Status" row in the table click the link of "Admin web form":
    <a href="https://user-images.githubusercontent.com/18533793/57779050-0bb31f00-772e-11e9-92dd-9f1f9cfaabfe.png"><img src="https://user-images.githubusercontent.com/18533793/57779050-0bb31f00-772e-11e9-92dd-9f1f9cfaabfe.png" height="300" /></a><br>

### 2. <u>Access by using a link</u>
The link format is `http(s)://root_url/SimplePhpFormBuilder/formadmin.php?id=X`,
Where X is the ID of the form.
* the ID of the form:
![](https://user-images.githubusercontent.com/18533793/57776076-45345c00-7727-11e9-95bb-3284d3002c8c.png)