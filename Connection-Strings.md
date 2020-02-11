Connection strings are used for connections. They are processed by MochaProvider.  It is an object to use in code.

### Examples
```C#
"Path = .\\Databases\\Personels.mochadb"
"Path = .\\Databases\\Personels.mochadb; Password=1234"
"Password= 1234;Path =.\\Databases.Personels.mochadb"
```
<br>

### Attributes
Attributes are features within the connection string.<br>
They are the main elements that allow the connection string to be created, and they all have their own unique functions.<br>
An attribute can be defined at most once in the connection string. A connection string must have defined the "Path" attribute.<br>
If an attribute is not defined or incorrectly defined, its default value is assigned.<br>
If more than one attribute is defined, the attributes are ';' should be separated by.
<table border="1">
    <tr>
        <td><strong>Path</strong></td>
        <td width="100%">Specifies the path of the database.</td>
        <td><strong>Data:</strong></td>
        <td>string</td>
    </tr>
    <tr>
        <td><strong>Password</strong></td>
        <td width="100%">Specifies the password of the database.</td>
        <td><strong>Data:</strong></td>
        <td>string</td>
    </tr>
    <tr>
        <td><strong>AutoConnect</strong></td>
        <td width="100%">If true, it is automatically connected to the database.</td>
        <td><strong>Data:</strong></td>
        <td>True/False</td>
    </tr>
</table>