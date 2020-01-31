Represents a column in the table. Consists of column data.<br>
It is an object to use in code.

#### Examples

Creates an empty column named "Name" and set data type is "String".
```C#
MochaColumn NameColumn = new MochaColumn("Name",MochaDataType.String);
```

<br>

Adds "Mertcan", "Mike", "Taner", "Emirhan" data to the column.
```C#
NameColumn.AddData("Mertcan");
NameColumn.AddData("Mike");
NameColumn.AddData("Taner");
NameColumn.AddData("Emirhan");
```

<br>

Deletes "Emirhan" data.
```C#
NameColumn.Remove("Emirhan");
```