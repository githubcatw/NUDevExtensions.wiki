# The Test Engine

Used for testing if the extensions are installed.

To run it, copy this to ```Start()``` of any script (or just use the [ready script](https://github.com/githubcatw/NUDevExtensions/wiki/Ready-Scripts#script-1---testengine)).
```c#
testEngine te = new testEngine();
te.test();
```

When you run it, you should see the following in the console.

![Hello! Welcome to NUDev Extensions version 2! UnityEngine.Debug:Log(Object) NUDevExtensions.testEngine:test() (at Assets/NUDevExtensions_v2.cs:93) Test:Start() (at Assets/Test.cs:11)](https://i.imgur.com/r1f0tsX.png)