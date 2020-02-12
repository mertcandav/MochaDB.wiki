Compiler events can address your search for extra functionality and your desire to track code.

### Compiler Events
<table border="1">
    <tr>
        <td><strong>OnStartDebug</strong></td>
        <td width="100%">It works when debugging starts.</td>
    </tr>
    <tr>
        <td><strong>OnSuccessFinishDebug</strong></td>
        <td width="100%">Line extraction is successful and works when completed.</td>
    </tr>
    <tr>
        <td><strong>OnFunctionInvoking</strong></td>
        <td width="100%">It takes place before a function is called.</td>
    </tr>
    <tr>
        <td><strong>OnFunctionInvoked</strong></td>
        <td width="100%">It takes place after a function is called.</td>
    </tr>
    <tr>
        <td><strong>OnEcho</strong></td>
        <td width="100%">It works when Echo is sent.</td>
    </tr>
</table>
<br>

### Example

```
compilerevent OnStartDebug()
{
    echo "Debugging is start!!"
}
```