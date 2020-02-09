Represents a single stack in the database. It is an object to use in code.<br>
Stacks are in tree structure. You can create the structure completely by yourself, special data structures can be useful when needed.

### Examples
This code creates a new Mocha Stack item and sets its name to "Users." It then changes its description to "Stack of user". If not set, the description is empty.
```C#
MochaStack stack = new MochaStack("Users");
stack.Description = "Stack of user.";
```

<br>

This code creates new items called "Admin", "Moderators" and "Personels" and adds them to the stack.
```C#
stack.Items.Add(new MochaStackItem("Admins"));
stack.Items.Add(new MochaStackItem("Moderators"));
stack.Items.Add(new MochaStackItem("Personels"));
```

<br>

This code adds new items by accessing the added items with index.
```C#
stacks.Items[0].Items.Add(new MochaStackItem("Mertcan"));
stacks.Items[0].Items.Add(new MochaStackItem("Taner"));
stacks.Items[1].Items.Add(new MochaStackItem("Emirhan"));
stacks.Items[1].Items.Add(new MochaStackItem("Erdem"));
stacks.Items[1].Items.Add(new MochaStackItem("Mustafa"));
stacks.Items[1].Items.Add(new MochaStackItem("Neşe"));
stacks.Items[2].Items.Add(new MochaStackItem("Cem"));
stacks.Items[2].Items.Add(new MochaStackItem("Yücel"));
stacks.Items[2].Items.Add(new MochaStackItem("Tuğba"))
stacks.Items[2].Items.Add(new MochaStackItem("Merve"))
```

<br>

The result of this code is the stack structure.
- <strong>Users</strong><br>
   - Admins
      - Mertcan
      - Taner
   - Moderators
      - Emirhan
      - Erdem
      - Mustafa
      - Neşe
   - Personels
      - Cem
      - Yücel
      - Tuğba
      - Merve