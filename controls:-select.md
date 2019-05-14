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
* Drop-down list.
![](https://user-images.githubusercontent.com/18533793/57646899-587de500-75ca-11e9-94cd-06f13844a158.png)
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
<td>Allow Multiple Selections</td>
<td>If selected then the list of the options will appear as a list and you can select more than one option by dragging the mouse or by pressing the "Ctrl" button on the keyboard and clicking the options you want to select.</td>
<td>no</td>
</tr>
<tr>
<td>Options</td>
<td>Options list table.<br>
In the left column you select the default option.<br>
In the middle column you enter the name of the option.<br>
In the right column, you enter the option value (Special characters and spaces are not allowed).
If you want to delete an option, in the row of the option you want to delete, click the red "x".
If you want to add an option, at the bottom of the table, click the "Add option" button.</td>
<td>yes</td>
</tr>
</tbody>
</table>