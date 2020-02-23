Represents a file in the file system. It is an object to use in code.

### Examples

Load MochaFile from ".\Avatars\Me.png" path.
```c#
MochaFile myAvatar = MochaFile.Load(".\\Avatars\\Me.png");
```

Get as text and Image.
```c#
string text = data.ToText();
Image picture = Image.FromStream(data.ToStream());
```