It represents a single sector in the database.
It is an object to use in code.

#### Examples

Creates a new sector and sets its name as "MySector".
```C#
MochaSector mySector = new MochaSector("MySector");
```
<br>

Creates a new sector and sets its name as "MySector". Set data is "Mertcan".
```C#
MochaSector mySector = new MochaSector("MySector","Mertcan");
```
<br>

Creates a new sector and sets its name as "MySector". Set data is "Mertcan" and description is "This is sector".
```C#
MochaSector mySector = new MochaSector("MySector","Mertcan","This is sector.");
```
<br>

Sets its data as "Mertcan Davulcu".
```C#
mySector.Data="Mertcan Davulcu"
```