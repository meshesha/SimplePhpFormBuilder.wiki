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
* Field for entering a number.
![](https://user-images.githubusercontent.com/18533793/57646906-59af1200-75ca-11e9-890e-520f01a90ddf.png)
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
<td>The type attribute specifies the type of element to display.
<br>Options:<br>
<b>Text field</b> - Free text field - There is no limit to the character type. <br>
<b>password</b> - Password field.<br>
<b>email</b> - Email field - Restricts to email address format.<br>
<b>color</b> - Colors selection field (currently not working in IE browser).<br>
<b>tel</b> - Colors selection field (currently not working in IE browser).
</td>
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
<td>Value</td>
<td>Initial value to field</td>
<td>no</td>
</tr>
<tr>
<td>Max Length</td>
<td>Limit the number of characters allowed in a field. If blank then there is no limitation (but limited in the settings of the database).</td>
<td>no</td>
</tr>
</tbody>
</table>
soon...