Here, we want to initialize the object. There is two ways to do this:

1. Create a blank action logger
```c#
object actionlist = new ActionLogger();
```

2. Create an action logger and initialize it's own actions
```c#
object actionlist = new ActionLogger(new string[] { "drink a coffee", "go to park", "visit china" });
```