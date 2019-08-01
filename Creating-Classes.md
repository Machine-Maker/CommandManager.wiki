All commands that you want to be handled by CommandManager must be placed in classes that extend `CommandBase`.

---
### `1. Creating the class`
Create a class called `CommandsClass` or really whatever you want, and make sure it extends `CommandBase`.
```java
public class CommandsClass extends CommandBase {

}
```
Later you can add [Global Annotations]() that cover all of the commands in that class.

---
### `2. Now you can add commands`
