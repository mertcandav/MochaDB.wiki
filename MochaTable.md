Represents a table in the database. It consists of columns and rows.
It is an object to use in code.

#### Examples

Creates an empty table named "Personels".
```C#
MochaTable PersonelTable = new MochaTable("Personels");
```

<br>

Adds the "ID", "Name" and "Age" columns.
```C#
PersonelTable.AddColumn(MochaDataType.AutoInt,"ID");
PersonelTable.AddColumn(MochaDataType.String,"Name");
PersonelTable.AddColumn(MochaDataType.Int32,"Age");
```

<br>

Adds "Mertcan" and 18 data to "Name" and "Age" columns. Assignment cannot be made because "ID" is AutoInt.
```C#
PersonelTable.Columns[1].AddData("Mertcan");
PersonelTable.Columns[2].AddData(18);
```
