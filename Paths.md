Paths are separated by ``/`` in the MochaDB system. The MochaPath object automatically converts ``\`` characters to ``/``.<br>
Paths are generally used in FileSystems and Elements. It is possible to take content as an element from the database directories using Path.

#### Database Paths
```Root```: Namespace of database root element, DANGER ZONE!<br>
```Sectors```: Namespace of sectors.<br>
```Stacks```: Namespace of stacks.<br>
```Tables```: Namespace of tables.<br>
```Logs```: Namespace of logs.<br>

#### Examples

How to get database password as element with using path?
```c#
var password = Db.GetElement("Root\\Password").ToString();
```

How to get sector as element with using path?
```c#
var sector_element = Db.GetElement("Sectors\\MySector").Value;
```