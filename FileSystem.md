Allows you to access and manage the file system in the FileSystem database.<br>
It is an object to use in code.

### Examples
```C#
MochaDatabase database = new MochaDatabase(".\\MyDatabase.mochadb");
MochaFileSystem filesystem = new MochaFileSystem(database);
```