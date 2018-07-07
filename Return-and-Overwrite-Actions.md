For example, your application's user wants to see list of actions. But you don't know how to return these, and overwrite them to specific file.

# Return specific and previous actions

## Return specific actions

Unlike [RemoveAction](https://github.com/KaanGaming/action-logger/wiki/Add-and-Remove-Actions#remove-action), this uses index numbers. If you want to return the specific actions, I explained there:

```c#
object actionlist = new ActionLogger(new string[] { "drink a coffee", "play a video game" });

label_FirstAction.Text = actionlist.ReturnSpecificAction(0); // return first action
// or use: Console.WriteLine(actionlist.ReturnSpecificAction(0));

label_SecondAction.Text = actionlist.ReturnSpecificAction(1); // return second action
// or use: Console.WriteLine(actionlist.ReturnSpecificAction(1));

// ...
```

## Return previous actions

If you want to return all previous actions, I explained there:

```c#
object actionlist = new ActionLogger(new string[] { "drink a coffee", "play a video game" });

string[] previousactions = actionlist.ReturnPreviousActions(); // get all previous actions

foreach(string action in previousactions)
{
   Console.WriteLine(action); 
}

/* Result:
drink a coffee
play a video game
/*
```

# Overwriting all actions to a single file

You want to make a memories book, for example. You can do something like that, here I explained:
```c#
object actionlist = new ActionLogger(new string[] { "play a video game", "drink a coffee", "do an exam", "all other random stuff" });

actionlist.OverwriteAllActions("C:\mymemories\memories.txt");
```