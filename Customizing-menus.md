It may be boring (or not, depends on who you ask) if everyone's menus looked identical. You get to customize many things about them:
+ [X] Welcome message
+ [ ] Formatting options

## Welcome message
When you show your menu to a user, it is common to find something like:
```
Hello user! Please choose among the following options:
1 - Blah blah
2 - Whatever
...
```

You want to be able to set that message, and perhaps you want to only show it when the user first enters the menu, and not every time he completes an option. Check out the `welcomeMsg` and `welcomeMsgDisplayScenario` properties to those ends

## Formatting options
Let's have a look at different ways you might want to display your options in an Index-based menu:

```
1 Option
1 - Option
[1] Option
Option - 1 // Please don't. But you could. But nobody wants you to.
```
You can choose to have your menu items printed however you like. The `itemPrintFormat` property of the `Menu` class allows you to set a string that defines how to print your items. Let's say we have an instance of the `Menu` class called `myMenu`:

```d
myMenu.itemPrintFormat = "[" ~ myMenu.printItemIdKeyword ~ "] " ~ myMenu.printItemTextKeyword; // Yield an output like "[1] Option"
myMenu.itemPrintFormat = myMenu.printItemIdKeyword ~ "- " ~ myMenu.printItemTextKeyword; // Yield an output like "1 - Option"
```