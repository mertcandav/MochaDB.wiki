Represents a single stack item or an item of the stack item. It is an object to use in code.<br>
Items can be added nested.

### Examples
The code below creates a new item and sets its name to "MyItem". Sets its description to "My stack item" and its value to "My item value". If the description and value are not set, they are empty by default.
```C#
MochaStackItem item = new MochaStackItem("MyItem");
item.Description = "my stack item"
item.Value = "My item value"
```

<br>

Items can be added nested. However, their names must be unique, otherwise you will get an error.
```C#
item.Items.Add(new MochaStackItem("item"));
item.Items.Add(new MochaStackItem("item0"));
item.Items.Add(new MochaStackItem("item1"));
```