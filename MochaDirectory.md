Represents a directory in the file system. It is an object to use in code.

### Examples
Create a new MochaDirectory and set the name is "Secondary disk".
```c#
MochaDirectory pictures = new MochaDirectory("Pictures");
```

Create a new MochaDirectory and add file from ".\\Logs.txt" path in directory's files.
```c#
MochaDirectory logs = new MochaDirectory("Logs");
logs.Files.Add(MochaFile.Load(".\\Logs.txt"));
disk.Directories.Add(logs,"C");
```