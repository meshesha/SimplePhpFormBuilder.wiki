![](https://user-images.githubusercontent.com/18533793/57570943-33457700-7410-11e9-8015-a12a43214a70.png)
# [General settings](https://user-images.githubusercontent.com/18533793/57570887-bd411000-740f-11e9-9dbc-eb7f0084fcf9.png)
<table>
<tbody>
<tr>
    <td>Name</td>
    <td>Description</td>
    <td>Default value</td>
</tr>
<tr>
<td>Application Mode</td>
<td>Application Mode: 0- Debag, 1- Production.<br>Debug mode will show the <a href="https://files.nette.org/git/doc-3.0/qs-tracybar.png">Tracy</a> toolbar on all pages.</td>

<td>Production</td>
</tr>
<tr>
<td>Max file seize</td>
<td>default max file size allowed (Bytes). 1KB = 1024 Bytes. 1MB = 1048576 Bytes</td>
<td>1048576 Bytes (1MB)</td>
</tr>
<tr>
<td>Enable User registration</td>
<td><a href="https://user-images.githubusercontent.com/18533793/57574973-9ce27700-744a-11e9-828c-63847f3816ea.png" target="_blank">Enable User registration/Create new account</a></td>
<td>Yes</td>
</tr>
<tr>
<td>Auto registration</td>
<td>Accept automatically user registration after verification.<br>If enabled, once the user verifies by email, it will be added to a list of 'users' and deleted from a 'registration request' list. And if not enabled, The user request will remain on the list of 'registration request' until it is approved manually by the administrator.</td>
<td>Yes</td>
</tr>
<tr>
<td>New User Default Group</td>
<td>A group to which a user will be associated when registering a new user, if not associated with any group when creating the new user.Therefore, it is recommended to create a new group and associate new users with it.</td>
<td>Managers</td>
</tr>
<tr>
<td>Enable User Password Recovery</td>
<td>Enable User Password Recovery (<a href="https://user-images.githubusercontent.com/18533793/57574969-9522d280-744a-11e9-8b09-f7d225a8d00e.png" target="_blank">"Forgot password"</a>)</td>
<td>Yes</td>
</tr>
<tr>
<td>set Administrator Users As Default Form Manager</td>
<td>set Administrator Users As Default Form Manager if form managers not set in form.</td>
<td>Yes</td>
</tr>
<tr>
<td>Enable Cookies</td>
<td>Allow cookies to be used to avoid filling out a form more than once</td>
<td>No</td>
</tr>
<tr>
<td>Cookies Lifetime</td>
<td>Cookies lifetime (in days).</td>
<td>30 (days)</td>
</tr>
<tr>
<td>Enable Form-Managers Edit Form Tamplate</td>
<td>Enable Form-Managers Edit Form Tamplate</td>
<td>Yes</td>
</tr>
</tbody>
</table>

***
# [Email settings](https://user-images.githubusercontent.com/18533793/57570888-bdd9a680-740f-11e9-8ff2-621cc4f9adc8.png)
<table>
<tbody>
<tr>
<td>Name</td>
<td>Description</td>
<td>Default value</td>
</tr>
<tr>
<td>SMTP host</td>
<td>Sets the SMTP hosts of your Email hosting</td>
<td>localhost</td>
</tr>
<tr>
<td>SMTP port</td>
<td>ets the default SMTP server port</td>
<td>25</td>
</tr>
<tr>
<td>SMTP Auth</td>
<td>Sets SMTP authentication. Utilizes the Username and Password variables</td>
<td>false</td>
</tr>
<tr>
<td>SMTP Username</td>
<td>Sets SMTP username</td>
<td></td>
</tr>
<tr>
<td>SMTP Password</td>
<td>Sets SMTP password</td>
<td></td>
</tr>
<tr>
<td>SMTP Secure</td>
<td>Sets connection prefix. Options are "", "ssl" or "tls"</td>
<td></td>
</tr>
<tr>
<td>From Email</td>
<td>Sets the From email address for the message</td>
<td>info@localhost.com</td>
</tr>
<tr>
<td>From Name</td>
<td>Sets the From name of the message</td>
<td>localhost</td>
</tr>
<tr>
<td>Verification Mail Subject</td>
<td>The Subject of the Verification Mail Subject message</td>
<td>"Email Verification"</td>
</tr>
<tr>
<td>Reset password mail subject</td>
<td>The Subject of the Reset password mail message</td>
<td>"Reset password"</td>
</tr>
</tbody>
</table>

***
# [Default form style](https://user-images.githubusercontent.com/18533793/58741191-f709a300-841e-11e9-9a39-c25ae621f96a.png)
<table>
    <tbody>
        <tr>
            <td>Name</td>
            <td>Description</td>
            <td>Default value</td>
        </tr>
        <tr>
            <td>Form body bgcolor 1:</td>
            <td>Sets form body bgcolor 1</td>
            <td>
                <div>
                    <div>rgba(44, 43, 239, 0.55)</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgcolor 2:</td>
            <td>Sets form body bgcolor 2</td>
            <td>
                <div>
                    <div>rgb(29, 59, 238)</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgcolors angle:</td>
            <td>Linear gradient color angle</td>
            <td>
                <div>
                    <div>0</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Max Form body bgImage size:</td>
            <td>Max Form body bgImage size allowed (Bytes). 1KB = 1024 Bytes. 1MB = 1048576 Bytes</td>
            <td>
                <div>
                    <div>1048576</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgImage attachment:</td>
            <td>Form body bgImage attachment</td>
            <td>
                <div>
                    <div>scroll</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgImage position:</td>
            <td>Form body bgImage position</td>
            <td>
                <div>
                    <div>center center</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgImage repet:</td>
            <td>Form body bgImage repet</td>
            <td>
                <div>
                    <div>repeat</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form body bgImage size:</td>
            <td>Form body bgImage size</td>
            <td>
                <div>
                    <div>auto</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form width:</td>
            <td>Form width (%)</td>
            <td>
                <div>
                    <div>80</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Vertical margin:</td>
            <td>Form Vertical margin (%)</td>
            <td>
                <div>
                    <div>5</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form bgcolor:</td>
            <td>Form Background Color</td>
            <td>
                <div>
                    <div>rgba(255, 255, 255, 1)</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form Opacity:</td>
            <td>Form Opacity (%)</td>
            <td>
                <div>
                    <div>100</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form border size:</td>
            <td>Form border size (px)</td>
            <td>
                <div>
                    <div>1</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form border type:</td>
            <td>Form border type</td>
            <td>
                <div>
                    <div>solid</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form border color:</td>
            <td>Form border color</td>
            <td>
                <div>
                    <div>rgba(0, 0, 0, 1)</div>
                </div>
            </td>
        </tr>
        <tr>
            <td>Form border radius:</td>
            <td>Form border radius size (px)</td>
            <td>
                <div>
                    <div>5</div>
                </div>
            </td>
        </tr>
    </tbody>
</table>