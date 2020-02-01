Conditions can be used with three keywords. Special signs are used for comparison.
<br>
### Condition keywords
<table border="1">
    <tr>
        <td><strong>if</strong></td>
        <td width="100%">Indicates the start of the first condition.</td>
    </tr>
    <tr>
        <td><strong>elif</strong></td>
        <td width="100%">If there was no first condition, it shows the alternative conditions that may be after that.</td>
    </tr>
    <tr>
        <td><strong>else</strong></td>
        <td width="100%">If there are no conditions and alternative conditions, it will happen.</td>
    </tr>
</table>
<br>

### Compare Marks
<table border="1">
    <tr>
        <td>==</td>
        <td width="100%">Equal.</td>
    </tr>
    <tr>
        <td>!=</td>
        <td width="100%">Not equal.</td>
    </tr>
    <tr>
        <td>></td>
        <td width="100%">Bigger</td>
    </tr>
    <tr>
        <td><</td>
        <td width="100%">Smaller</td>
    </tr>
    <tr>
        <td>>=</td>
        <td width="100%">Equal bigger</td>
    </tr>
    <tr>
        <td><=</td>
        <td width="100%">Equal smaller</td>
    </tr>
</table>
<br>

<strong>Example Code</strong>
```
func Main()
{
    String data = GETSECTORDATA:User
    if data == "Mertcan"
    {
        echo "User code is: 0x837289"
    }
    elif data == "Taner"
    {
        echo "User code is: 0x2224"
    }
    elif data == "Emirhan"
    {
        echo "User code is: e4252"
    }
    else
    {
        echo "User is not found!"
    }
}
```

<br>
<table border="1"></table><br>

More than one condition cannot be used at the same time!<br>
True:<br>
```
if member == "Mertcan"
{
    if admin == True
    {
        echo "Member is admin!"
    }
}
```
False:
```
if member == "Mertcan" && admin == True
{
    echo "Member is admin!"
}
```

<br>

Also, the condition should not be written contiguously.<br>
True:<br>
```
if member == "Mertcan"
{
    echo "Member is Mertcan"
}
```
False:
```
if member=="Mertcan"
{
    echo "Member is Mertcan"
}
```