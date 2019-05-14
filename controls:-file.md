<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls">controls</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-header">header</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-text">text</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-textarea">textarea</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-paragraph">paragraph</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-select">select</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-checkbox-group">checkbox-group</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-radio-group">radio-group</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-file">file</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-date">date</a>
 | 
<a href="https://github.com/meshesha/SimplePhpFormBuilder/wiki/controls:-number">number</a>

***
* File-select field and a "Browse" button for file uploads.
![](https://user-images.githubusercontent.com/18533793/57647263-24ef8a80-75cb-11e9-841d-9ee4b793f794.png)
<table>
<tbody>
<tr>
<td>Field Name</td>
<td>Description</td>
<td>Is required?</td>
</tr>
<tr>
<td>Label</td>
<td>label for the field element.</td>
<td>recommended</td>
</tr>
<tr>
<td>Class</td>
<td>
<p>The class attribute is used to define styles for elements in css file.Required for developers. For future use.</p>
</td>
<td>
<p>no</p>
</td>
</tr>
<tr>
<td>Type</td>
<td>The type attribute specifies the type of element to display.<br>Currently only one option is available ("File Upload").</td>
<td>yes</td>
</tr>
<tr>
<td>Required</td>
<td>
<p>The required attribute is a boolean attribute.When present, it specifies that an input field must be filled out before submitting the form.&lt;br&gt;Displays a red asterisk next to the field label.</p>
</td>
<td>no</td>
</tr>
<tr>
<td>Help Text</td>
<td>Displays a question mark next to the field label. When you move with your mouse cursor, the help text is displayed inside a tooltip</td>
<td>no</td>
</tr>
<tr>
<td>Placeholder</td>
<td>
<p>The placeholder attribute specifies a short hint that describes the expected value of an input field (e.g. a sample value or a short description of the expected format).</p>
<p>The short hint is displayed in the input field before the user enters a value.</p>
</td>
<td>no</td>
</tr>
<tr>
<td>Name</td>
<td>
<p>The name attribute specifies a uniq name for the element.</p>
<p>This name attribute used as a reference when the data is submitted.</p>
</td>
<td>yes</td>
</tr>
<tr>
<td>Multiple Files</td>
<td>If checked then this allow users to upload multiple files</td>
<td>no</td>
</tr>
<tr>
<td>File max size</td>
<td>The maximum file size allowed to upload.</td>
<td>yes</td>
</tr>
<tr>
<td>File size units</td>
<td>Maximum file size units.<br>Along with the value set in "File max size", sets the full value of the maximum file size allowed to upload.<br>Option:<br>
- Bytes<br>
- Killobyte(kB)<br>
- Megabyte(MB)
</td>
<td>yes</td>
</tr>
</tbody>
</table>

soon...