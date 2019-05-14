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
* Checkbox -  select one or more options of a limited number of choices.
![](https://user-images.githubusercontent.com/18533793/57734453-93efe080-76aa-11e9-83fc-d09fd6bcb819.png)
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
<td>The type attribute specifies the type of element to display.</td>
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
<td>Toggle</td>
<td>use toggle Switch instead checkboxes: <img src="https://user-images.githubusercontent.com/18533793/57734455-94887700-76aa-11e9-9e33-537dd0cb85e3.png" /></td>
<td>no</td>
</tr>
<tr>
<td>Inline</td>
<td>Displays the options in a column instead of rows: <img src="https://user-images.githubusercontent.com/18533793/57734456-94887700-76aa-11e9-9879-e4dbcf2c281a.png" /></td>
<td>no</td>
</tr>
<tr>
<td>Enable "Other"</td>
<td>If checked, it allows users to enter an unlisted option: <img src="https://user-images.githubusercontent.com/18533793/57734458-94887700-76aa-11e9-81a3-0ec06e6c9ae1.png" /></td>
<td>no</td>
</tr>
<tr>
<td>Options</td>
<td>Options list table.<br>
<ul>
<li>In the left column you select the default options.</li>
<li>In the middle column you enter the name of the option.</li>
<li>In the right column, you enter the option value (Special characters and spaces are not allowed).</li>
<li>If you want to delete an option, in the row of the option you want to delete, click the red "x".</li>
<li>If you want to add an option, at the bottom of the table, click the "Add option" button.</li>
</ul>
</td>
<td>yes</td>
</tr>
</tbody>
</table>