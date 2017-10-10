Welcome to the BotBuilder.Standard wiki!

This repository contains my current as well as previous attempts to make [`Microsoft/BotBuilder`](https://github.com/Microsoft/BotBuilder) work on .NET Core, which will consequently enables you to run the bots on Linux. To begin with, the repository is just a fork from Microsoft's, but later I thought it was almost impossible that I could merge my huge & dirty commits back to the official repository. So this repository is now just detached to a stand-alone one.

This repository contains unofficially ported versions of BotBuilder. By using the releases in this repository, you understand that you are at the risk of unreported bugs in the library. Still, you can help with this version by opening an issue or PR ;-)

This repository maintained by an individual who intended to make a bot out of this. Sadly, he's currently busy with his real life, which means it would be some time before he had a chance to taste the BotBuilder running on Linux. Fortunately, with the new directory structure, it's relatively easy (I hope so) to just fetch and merge from Microsoft's official master branch without almost any conflicts.

## The branches
There are currently several branches in the repository, in the order of creation
* [`portable`](https://github.com/CXuesong/BotBuilder.Standard/tree/portable) [.NET Core 1.0] [\[Notes\]](https://github.com/CXuesong/BotBuilder.Standard/blob/portable/CSharp/README_PORTABLE.md): The very first attempt. Inspired by Microsoft/BotBuilder#572 and Microsoft/BotBuilder#2289. Used `Newtonsoft.Json` with some hacks on `JsonConverter` to completely dispense with binary serialization. Ported major part of the BotBuilder library. Put the ported projects beside the original ones.
* [`netcore2`](https://github.com/CXuesong/BotBuilder.Standard/tree/netcore2) [.NET Core 2.0] [\[Notes\]](https://github.com/CXuesong/BotBuilder.Standard/blob/netcore2/CSharp/README_NETCORE2.md): Reintroduced binary serialization with some surrogate hacks that makes `BinaryFormatter` work with `Type`s, `Delegate`s, etc, taking the place of `Newtonsoft.Json`.
* [`netcore20+net45`](https://github.com/CXuesong/BotBuilder.Standard/tree/netcore20+net45) [.NET Core 2.0/.NET 4.5]: .
