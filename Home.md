Welcome to Ears! Ears is yet another furry player models mod. I'm not sorry.

Ears adds two new regions to the player model; one is ears (wow!) and the other is a tail.

The ears region is a double-sided 16x8 area that sticks out above the center of the player's head, and the tail is a rotated 12x8 area near the base of the player's torso. (Note: The tail does not come out of the true bottom of the torso, but a couple pixels up.)

For illustration, we'll be using a version of the Steve skin with all areas used by vanilla filled in with magenta:

<img src="https://blob.jortage.com/blobs/9/c0e/9c0ed5ca5a55d04319667c15f71ab0fabd3b54e97d62394365f7d956198bd7e36ad0848904f9dc330b90057b9fed13a3fe24d58d55c38d44eb47969874fed231" title="Ah, magic pink. A truly majestic color. No, my eyes aren't bleeding, it's cranberry juice."/><br/>

# A technical problem

*You can skip this section if you don't care about the technical details on how Ears works.*

Unfortunately, this is not how the skin truly looks once the client has loaded it; really, it looks like this:

<img src="https://blob.jortage.com/blobs/6/c56/6c56b9e3e24572de787a5300697ea9672f94de54fe4baafa0e44befb9cf034bb1cf187667445ec8cf840daab8cf91d071efff5bdfd39864987e5a40b5caae1d5" title="Come on, Mojang."/><br/>

Upon loading the skin, the client immediately sets the alpha channel on three areas to all `0xFF`. Unfortunately, we need this space, so the #1 thing the Ears mod does is patch the skin loader to be a bit less overzealous.

With Ears installed, the skin looks like this after loaded by the client:

<img src="https://blob.jortage.com/blobs/4/616/461630afb7e33b797f79b85209c581fbdcb6bc494956bf887f0c6b0b0d5b4f9f28add2f0c322af98b3836f4dd7e9c3b7664cc5e2fa52354ce73ef0284a043be5" title="I see daylight!"/><br/>

Still a lot of overspill, to be sure, but it's a major improvement.

# Let's get ears-y

The very first thing you need to do to a skin is add a special rectangle at `0, 32` with the exact color <code title="// chosen by fair dice roll
// guaranteed to be random">#3F23D8</code> that is 4x4. On our Steve skin, that looks like this (with the relevant area circled):

<img src="https://blob.jortage.com/blobs/c/474/c474253ceabafb0f1493060a9a5ab7ce9699fa8b9e081830de187fc94eb63ecf7b3a65d2f983737e7a53027693ef7969e45caf910e8c5dae2e6b8a32d75adc71" title="Magic pink, meet magic blue."/><br/>

***Beware PNG optimizers***. If you use a *lossy* optimizer that does color reduction like pngquant, that special Ears square might become a slightly wrong color and make Ears think your skin doesn't use its features.

Now that you've done this, these two green areas have acquired new and exciting features:

<img src="https://blob.jortage.com/blobs/2/934/29349cff81427c5926e81e0b7ba2bac010e6854ea2191f191ffea7f09791cb6065807a10c59127fa6f5e4e3b3866caf4a5daeaea38cf9d377d92c31a35248438" title="It's getting a bit crowded in here."/><br/>

# WIP. Saving as I write so I don't lose work.