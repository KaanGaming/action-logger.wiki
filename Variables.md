Every classes can have a variables, and we have one.

# List of variables:

1. ShowDate (boolean)

# Effects

ShowDate has an effect against `LogAction();`. If you want to use it, do the following:
```c#
object actionlist = new ActionLogger();
actionlist.ShowDate = true; // For example, it's 12:14:05, and we are in 10th January, 2018.

actionlist.LogAction("drink a coffee");

Console.WriteLine(actionlist.ReturnSpecificAction(0)); // Print the first action. You can use it for your console application.

/* Output:
[12:14:05|7.07.2018]drink a coffee
*/
```