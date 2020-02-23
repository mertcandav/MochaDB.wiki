Represents a disk in the file system. It is an object to use in code.

### Examples
Create a new MochaDisk. Set the root is "D" and name is "Secondary disk".
```c#
MochaDisk disk = new MochaDisk("D","Secondary disk");
```

Create a new MochaDirectory. Add file from ".\\Logs.txt" path in directory's files and add directory in disk directories.
```c#
MochaDirectory logs = new MochaDirectory("Logs");
logs.Files.Add(MochaFile.Load(".\\Logs.txt"));
disk.Directories.Add(logs,"C");
```