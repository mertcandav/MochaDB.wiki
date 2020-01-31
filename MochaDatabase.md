MochaDatabase, MochaDB accesses database files and offers the ability to manage them.
It is an object to use in code.

### Functions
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
        <td>RenameSector(string,string)</td>
        <td width="100%">Rename sector.</td>
    </tr>
    <tr>
        <td>GetSectors()</td>
        <td width="100%">Return sectors in database.</td>
    </tr>
</table>