Yeah, we can forget them by accident. And, when we log some of these useless actions, we need to remove them. There is how to do them:

## Log Action:
```c#
object actionlist = new ActionLogger();
actionlist.LogAction("play a video game");
```

## Remove Action:
```c#
object actionlist = new ActionLogger();

// Note that since we created this new object, it doesn't have any actions. So, we will add one:
actionlist.LogAction("do exam");

// Now, we will delete that existing object. Don't forget, this method just nullifies the specific action.
// We can only remove them by index, so make sure you didn't used a string.
// First item stands for 1, in this method.

actionlist.RemoveAction(1); // remove first item
```