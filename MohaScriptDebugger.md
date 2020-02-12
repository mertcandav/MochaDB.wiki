MochaScriptDebugger allows you to open and process a MochaScript file.<br>
The file it is linked to cannot be used until it is disconnected. "Dispose()" must be called to disconnect.<br>
It is an object to use in code.

## Examples

Creates a new MochaScriptDebugger and matches the file path shown.
```C#
MochaScriptDebugger debugger = new MochaScriptDebugger("path");
```

<br>

## Compile the MochaScript code.
While debugging MochaScript codes, they are handled by C# code and executed at the same time. If there is more than one error, the first error encountered will interrupt the situation with Exception.<br>
If the error is at a point where the code is not executed, you will not be aware of the error.

<br>

If there is a sector in the following code block, "Sector is exists!" Echo is given. If not, "Sector is not exists!" Echo is given. However, since both cases are met, the "else" block will never work and therefore you cannot get the "Example code" echo. Likewise, if there was an error in the code, it would not interrupt debugging. This can be an otherwise unreachable else block or a function that is never called. Variables cannot be used in queries, yet.
```
func Main() 
{
    Boolean state = EXISTSSECTOR:Password
    if state == True
    {
        echo "Sector is exists!"
    }
    elif state == False
    {
        echo "Sector is not exists!"
    }
    else
    {
        echo "Example code"
    }
}
```

<br>

Since Exception is given when the code goes to error, it will be healthier to compile with try-catch.
```C#
try {
    debugger.DebugRun();
    MessageBox.Show("Debugging the MochaScript code has been successfully completed!");
} catch(Exception excep) {
    MessageBox.Show(excep.Message);
}
```

<br>

When an "echo" is run in the code, if you don't process it, it will be as if there were none.<br>
You can use the "Echo" event to capture the "echo" commands.<br><br>
This example captures the "echo" event and can be shifted as a message by converting its message to string. The messages are given as "object". It can be used to exchange data between MochaScript and your code.
```C#
debugger.Echo += Debugger_Echo;

private void Debugger_Echo(object sender,MochaScriptEchoEventArgs e) {
    MessageBox.Show(e.Message.ToString());
}
```