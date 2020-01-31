MochaDatabase, MochaDB accesses database files and offers the ability to manage them.<br>
It provides easy management with the help of functions.<br>
The file it is linked to cannot be used until it is disconnected. "Dispose()" must be called to disconnect.<br>
It is an object to use in code.

### Examples
It connects to the MochaDB database in the file path.
```C#
MochaDatabase db = new MochaDatabase("path");
```

However, if there is password protection, you will get Exception. You should create the password so that it is correct;
```C#
MochaDatabase db = new MochaDatabase("path","password");
```

<br>

### Favorite Functions
#### General
<table border="1">
    <tr>
        <td>CheckMochaDB()</td>
        <td width="100%">Checks the suitability and robustness of the MochaDB database.</td>
    </tr>
    <tr>
        <td>ExistsElement()</td>
        <td width="100%">Checks for the presence of the element. Example path: MyTable/MyColumn</td>
    </tr>
    <tr>
        <td>GetPassword()</td>
        <td width="100%">Returns the password of the MochaDB database.</td>
    </tr>
    <tr>
        <td>SetPassword(string)</td>
        <td width="100%">Sets the MochaDB Database password.</td>
    </tr>
    <tr>
        <td>GetDescription()</td>
        <td width="100%">Returns the description of the database.</td>
    </tr>
    <tr>
        <td>GetDescription(string)</td>
        <td width="100%">Sets the description of the database.</td>
    </tr>
    <tr>
        <td>Reset()</td>
        <td width="100%">MochaDB checks the existence of the database file and if not creates a new file. ALL DATA IS LOST!</td>
    </tr>
    <tr>
        <td>GetXML()</td>
        <td width="100%">Return xml schema of database.</td>
    </tr>
</table>

<br>

#### Sectors
<table border="1">
    <tr>
        <td>AddSector(MochaSector)</td>
        <td width="100%">Add sector.</td>
    </tr>
    <tr>
        <td>RemoveSector(string)</td>
        <td width="100%">Remove sector by name.</td>
    </tr>
    <tr>
        <td>GetSectorData(string)</td>
        <td width="100%">Return data of sector by name.</td>
    </tr>
    <tr>
        <td>SetSectorData(string,string)</td>
        <td width="100%">Set data of sector by name.</td>
    </tr>
    <tr>
        <td>GetSectorDescription(string)</td>
        <td width="100%">Get description of sector by name.</td>
    </tr>
    <tr>
        <td>GetSectorDescription(string,string)</td>
        <td width="100%">Set description of sector by name.</td>
    </tr>
    <tr>
        <td>GetSectors()</td>
        <td width="100%">Return sectors in database.</td>
    </tr>
    <tr>
        <td>ExistsSectors(string)</td>
        <td width="100%">Returns whether there is a sector with the specified name.</td>
    </tr>
</table>

<br>

#### Tables
<table border="1">
    <tr>
        <td>AddTable(MochaTable)</td>
        <td width="100%">Add table.</td>
    </tr>
    <tr>
        <td>RemoveTable(string)</td>
        <td width="100%">Remove table by name.</td>
    </tr>
    <tr>
        <td>RemoveTable(string)</td>
        <td width="100%">Remove table by name.</td>
    </tr>
    <tr>
        <td>GetTable(string)</td>
        <td width="100%">Return table by name.</td>
    </tr>
    <tr>
        <td>GetTables()</td>
        <td width="100%">Return tables in database.</td>
    </tr>
    <tr>
        <td>ExistsTable(string)</td>
        <td width="100%">Returns whether there is a table with the specified name.</td>
    </tr>
</table>

<br>

#### Columns
<table border="1">
    <tr>
        <td>AddColumn(string,MochaColumn)</td>
        <td width="100%">Add colum in table.</td>
    </tr>
    <tr>
        <td>RemoveColumn(string,string)</td>
        <td width="100%">Remove column from table by name.</td>
    </tr>
    <tr>
        <td>RemoveColumn(string,string)</td>
        <td width="100%">Remove column from table by name.</td>
    </tr>
    <tr>
        <td>GetColumns(string)</td>
        <td width="100%">Return columns in table by name.</td>
    </tr>
    <tr>
        <td>ExistsColumn(string,string)</td>
        <td width="100%">Returns whether there is a column with the specified name.</td>
    </tr>
</table>

<br>

#### Rows
<table border="1">
    <tr>
        <td>AddRow(string,MochaRow)</td>
        <td width="100%">Add row in table.</td>
    </tr>
    <tr>
        <td>RemoveRow(string,int)</td>
        <td width="100%">Remove row from table by index.</td>
    </tr>
    <tr>
        <td>GetRow(string,int)</td>
        <td width="100%">Return row from table by index.</td>
    </tr>
    <tr>
        <td>GetRows(string)</td>
        <td width="100%">Return rows from table.</td>
    </tr>
</table>

<br>

#### Datas
<table border="1">
    <tr>
        <td>AddData(string,string,MochaData)</td>
        <td width="100%">Add data.</td>
    </tr>
    <tr>
        <td>UpdateData(string,string,int,object)</td>
        <td width="100%">Update data by index.</td>
    </tr>
    <tr>
        <td>GetData(string,string,int)</td>
        <td width="100%">Return data by index.</td>
    </tr>
    <tr>
        <td>GetDatas(string,string)</td>
        <td width="100%">Return datas in column from table by name.</td>
    </tr>
</table>