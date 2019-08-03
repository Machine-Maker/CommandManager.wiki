All commands that you want to be handled by CommandManager must be placed in classes that extend `CommandBase`.  

**NOTE:** I recommend (if this applies to your IDE) turning on importing of subclasses otherwise your code will start to look strange. In Intellij, go to **Settings | Editor | Java | Imports** and turn on `Insert imports for inner classes`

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
