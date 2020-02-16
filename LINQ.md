### Examples

It takes the first letter of their name "M".
```C#
MochaDatabase db = new MochaDatabase("path=.\\mydb.mochadb");
var datas =
    from value in db.GetDatas("Personels","Name")
    where value.ToString()[0] == 'M'
    select value;
```

<br>

It takes records between the ages of 18 and 30 and ranks from small to large.
```C#
MochaDatabase db = new MochaDatabase("path=.\\mydb.mochadb");
MochaTable personels = (MochaResult<MochaTable>)db.GetTable("Personels");
var datas =
    from value in personels.Rows
    where ((int)value.Datas[2]) >= 18 && 30 <= ((int)value.Datas[2])
    select value;
```
