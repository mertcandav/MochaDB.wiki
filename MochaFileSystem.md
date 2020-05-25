Allows you to access and manage the file system in the FileSystem database.<br>
It is an object to use in code.

<br>

MochaDB's file system like a operating system's file systems.<br>
If you are familiar, you are unlikely to have difficulty understanding.

### Examples
Creates a new MochaFileSystem and creates a MochaDatabase and adds a reference.
```C#
MochaDatabase database = new MochaDatabase(".\\MyDatabase.mhdb");
MochaFileSystem filesystem = new MochaFileSystem(database);
```
<br>

<strong>WARNING</strong><br>
It can be dangerous when it is not necessary to create it normally.
It requires you to have the MochaDatabase object, but remember, the "FileSystem" property of the MochaDatabase object already returns a MochaFileSystem object that is mapped to it.

<br>

### FileSystem use examples
Upload png file and get from filesystem for set to picturebox's image.
```C#
database.FileSystem.UploadFile(".\\Pictures\\Avatar.png",
    "C/AppDocuments/Pictures/Avatar.png");
pictureBox1.Image = Image.FromStream(
    database.FileSystem.GetFile("C/AppDocuments/Pictures/Avatar.png").Value.Stream)
```

Upload txt file and get from filesystem for set to string variable.
```C#
database.FileSystem.UploadFile(".\\Logs.txt","C/AppDocuments/Logs/Logs.txt");
string logs = database.FileSystem.GetFile("C/AppDocuments/Logs/Logs.txt").Value.ToText();
```