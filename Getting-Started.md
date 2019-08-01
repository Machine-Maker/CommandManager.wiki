## Welcome to paradise   
Setting up the backbone of your plugin, commands and permissions and whatnot, can be not fun and takes time away from the cooler features that you are developing! Well this ONE class utility will simplify that greatly!

---
### `1. Adding the class to your plugin`
First you must add the CommandManager class file to your plugin. You can find the file [here](https://raw.githubusercontent.com/Machine-Maker/CommandManager/master/CommandManager.java) or in the Code section of this repository.

Create a new class in your plugin named CommandManager and paste the code in.   
NOTE: Don't forget to change the **package name** because that will be different for you!   
```java 
package me.machinemaker.commandmanager;
```

---
### `2. Create a CommandManager instance`
Somewhere in your code, probably in your `onEnable()` method, you need to create a CommandManager (CM) instance.
```java
CommandManager cm = new CommandManager(plugin)
```
*NOTE:* You must give the constructor the instance of your main plugin class. If this is in your onEnable() method, just use:
```java
new CommandManager(this)
```

---
### `3. Add the classes with your commands`
Now you have to tell CM where your commands are. You can do this by using the `addClass(CommandBase instance)`. All of your classes with commands that you want to be handled by CommandManager must extend CommandBase. You can find information about [creating those classes here](https://github.com/Machine-Maker/CommandManager/wiki/Creating-Command-Classes).

