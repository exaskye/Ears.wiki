NSSS doesn't have a proper loader around it that supports class patching. So, Ears for NSSS comes with a Java agent.

**Ears for NSSS is *not* a jar mod! If you install it as one, the game will crash with a message pointing you here.** (The reason it is not a jar mod is to ensure it stays compatible with future updates to NSSS without changes from me, without accidentally clobbering new changes to NSSS.)

You'll need to specify the Java agent as a JVM argument. The simplest installation possible follows:

* Download ears-nsss-VERSION.jar from [GitHub releases](https://github.com/unascribed/Ears/releases) into your NSSS game directory. The one with "saves" and such.
* Rename it to "ears.jar".
* Add `-javaagent:ears.jar` to your JVM arguments.

The directory should look something like this:

![](https://blob.jortage.com/blobs/c/b79/cb797146a4fb4d74bb607efa36fe0ee6b0181696bb2c2aa0e6c1e91f750de75c65be88680ac0f3b6d1af483c65685d017075f901062bd53d836e4869e0fe6f96)

That's it; you should see "Hello from Ears!" as the very first line in your game output if it worked.