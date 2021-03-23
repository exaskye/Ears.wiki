<img src="https://unascribed.com/ears-banner.png" width="512" title="Seen this banner enough times yet?"/>

<strong title="WELCOME! IT'S ELF'S WORLD">Welcome to Ears!</strong> Ears is yet another furry player models mod. <span title="I will never apologize for expressing myself, and nobody should.">I'm not sorry.</span>

# New: Ears Skin Manipulator

Check out the [Ears Skin Manipulator](https://unascribed.com/ears) for a live preview of your skin, and an easy way to configure the post-1.2.0 regions and associated magic pixels. You can use the sample skin system to figure out what the regions look like and where they are on the skin PNG.

The Manipulator is considered the current documentation, but it's still in beta. The old documentation that only describes how to use the pre-1.2.0 regions follows.

# Old Documentation

Ears adds two new regions to the player model; one is ears (wow!) and the other is a tail. Of course, the ears region is just *called* that because it's snappy and for the parallel with Tails; you can put whatever you want there. Horns, antlers, <a href="https://tvtropes.org/pmwiki/pmwiki.php/Main/IdiotHair" title="Warning: TVTropes link.">ahoge</a>, some combination thereof... whatever you want.

The ears region is a double-sided 16×8 area that sticks out above the center of the player's head, and the tail is a rotated 8×12 area near the base of the player's torso. (The tail does not come out of the true bottom of the torso, but a couple pixels up.) **Note**: v1.2.0 added a bunch of new regions and new ways of using the existing regions, but that hasn't been documented yet. Sorry.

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
// guaranteed to be random">#3F23D8</code> that is 4×4. On our Steve skin, that looks like this (with the relevant area circled):

<img src="https://blob.jortage.com/blobs/c/474/c474253ceabafb0f1493060a9a5ab7ce9699fa8b9e081830de187fc94eb63ecf7b3a65d2f983737e7a53027693ef7969e45caf910e8c5dae2e6b8a32d75adc71" title="Magic pink, meet magic blue."/><br/>

***Beware PNG optimizers***. If you use a *lossy* optimizer that does color reduction like pngquant, that special Ears square might become a slightly wrong color and make Ears think your skin doesn't use its features.

Now that you've done this, these green areas have acquired new and exciting features:

<img src="https://blob.jortage.com/blobs/2/934/29349cff81427c5926e81e0b7ba2bac010e6854ea2191f191ffea7f09791cb6065807a10c59127fa6f5e4e3b3866caf4a5daeaea38cf9d377d92c31a35248438" title="It's getting a bit crowded in here."/><br/>

Note the fact "Ears (back)" is rotated 90°; this is because that area *really is* rotated. There's not enough space on the skin texture for two right-side-up 16×8 areas, so a compromise was made.

<details>
<summary>Tip for GIMP users</summary>
A little-known feature is the ability to <i>rotate the canvas</i>. Just hold shift and middle-click drag; use ctrl to constrain angles. By doing this you can rotate the entire canvas by 90° while you work on the back of the ears.
</details>

Let's draw some arrows on our regions and make the back Ears area red so we can tell what's going on ingame.

<img src="https://blob.jortage.com/blobs/1/6d3/16d3550d8d9d911e13c4fed1050fa566ba56f805c1e1240442728cf8f210829eccb09bb5add7ce8b650167f01b3d80fe78fdec927723a09cc31c24f1ed5813e8" title="If you think these colors are bad, you should try being the one editing these skins at 1200% zoom at 1 in the morning."/><br/>

Now that we have some illustrative arrows and useful colors, let's go in game and see what happened to our delicious eye-searing pixels.

<img width="1280" src="https://blob.jortage.com/blobs/6/bd0/6bd0bb5d4906ab6376fd0d50d53c1fca81a1f3e7b5457c905ed589c5dedba74768b0eb4ee67a18fb923a311e15217f102357bd83c762b14340b1e34bbf248cf1" title="AAA MY EYES"/><br/>

Er, let's turn off those pink layers.

<img width="1280" src="https://blob.jortage.com/blobs/9/f3a/9f3a31a9fd42e1b21a339d72bdc5e9accb8e58acb490fc811cf402fe560adef6f1595f01ac25a64d935ad2e1081f70c4f0b7f0619fd877555f377bac2fe9d75c" title="A familiar face, now with a weird hat."/><br/>
<img width="1280" src="https://blob.jortage.com/blobs/1/8a9/18a9ff49d96abce20ecb6d4857cbf2203293cf8f061ad9421587ea0f8ba8bbc8840c6b90462899f80783f09e1ae6d63590ca5158119595d52499b444671ebe2c" title="*freecams behind you* nothin' personnel, kid"/><br/>

Note that the tail is attached just above the base of the torso; exactly two pixels, in fact.

<img width="1280" src="https://blob.jortage.com/blobs/7/8a3/78a3621422a17b753c94cd0eaac6fc2fa958470f3c1cd87c7211c099ff2e9ca281466014dc2930f1e7d3c0d8e2c2a8ed9012b26ba88348c06437fe6bb83ad459" title="I don't have any witty text to put here. Sorry."/><br/>

The tail also sways backward just a bit while walking to avoid clipping *too* badly into the legs.

Hopefully that's enough to help you understand how the mod works and how to make a skin using it. Please [open an issue](https://github.com/unascribed/Ears/issues/new?labels=question) if you have further questions.