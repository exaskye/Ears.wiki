NFC doesn't have a proper loader around it that supports class patching. So, Ears for NFC comes with a Java agent.

You'll need to specify the Java agent as a JVM argument. The simplest installation possible follows:

* Download ears-nfc-VERSION.jar from [GitHub releases](https://github.com/unascribed/Ears/releases) into your NFC game directory. The one with "NFCsaves" and such.
* Rename it to "ears.jar".
* Add `-javaagent:ears.jar` to your JVM arguments.

That's it; you should see "Hello from Ears!" as the very first line in your game output if it worked.