<table border="1">
    <tr>
        <td><strong>Provider</strong></td>
        <td width="100%">Indicates a MochaDB connection.</td>
    </tr>
    <tr>
        <td><strong>Begin</strong></td>
        <td width="100%">Indicates that script functions have started.</td>
    </tr>
    <tr>
        <td><strong>Final</strong></td>
        <td width="100%">Indicates that script functions have end, the codes that follow are not considered.</td>
    </tr>
    <tr>
        <td><strong>func</strong></td>
        <td width="100%">Specifies a function.</td>
    </tr>
    <tr>
        <td><strong>compilerevent</strong></td>
        <td width="100%">Specifies a compiler event.</td>
    </tr>
    <tr>
        <td><strong>echo</strong></td>
        <td width="100%">Sends an echo of type "object".</td>
    </tr>
    <tr>
        <td><strong>delete</strong></td>
        <td width="100%">Deletes from memory the specified variable.</td>
    </tr>
    <tr>
        <td><strong>nil</strong></td>
        <td width="100%">Specifies a null content.</td>
    </tr>
</table>

<br>

No code that follows the "final" keyword will be executed.<br>
When you try to call the "EchoAuthor" function in the code below, you will get an error that there is no such function.
```
Final

func EchoAuthor()
{
    echo "Mertcan Davulcu"
}
```