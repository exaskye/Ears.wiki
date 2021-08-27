NFC doesn't have a proper loader around it that supports class patching. So, Ears for NFC comes with a Java agent.

**Ears for NFC is *not* a jar mod! If you install it as one, the game will crash with a message pointing you here.** (The reason it is not a jar mod is to ensure it stays compatible with future updates to NFC without changes from me, without accidentally clobbering new changes to NFC.)

You'll need to specify the Java agent as a JVM argument. The simplest installation possible follows:

* Download ears-nfc-VERSION.jar from [GitHub releases](https://github.com/unascribed/Ears/releases) into your NFC game directory. The one with "NFCsaves" and such.
* Rename it to "ears.jar".
* Add `-javaagent:ears.jar` to your JVM arguments.

The directory should look something like this:

![](https://blob.jortage.com/blobs/d/249/d2498eafc425d1cffc3858d6af1ca238d6765808844ebf3251116fcff7e57f87b85d743b80963684725a4a06d3e390116268dee411bde5ff5573192c710ee852)

That's it; you should see "Hello from Ears!" as the very first line in your game output if it worked.