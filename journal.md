---
title: "OpenRack"
github: "https://github.com/ELPatitoLoco/OpenRack/"
description: "The most accessible, cheapest possible rack for anyone starting or wanting to start their own home lab, the project features an open modular server rack meant to be built from the cheapest materials possible without compromising quality and reliability."
created_at: "2026-11-10"
total_time: "19h 42m"
---

# November 17, 2026: Research, objectives and cad modeling!
<!-- fabricate:entry 3285 -->

First off, I have to admit I started this project because I'm a bit too cheap to go out and buy some secondhand low-end rack, knowing I could try and make one myself with far better quality and a more affordable price, or at least learn how to make one.  
The idea for the rack is to make it out of wood since it's the most available material anywhere and it tends to be pretty cheap, also, it's pretty easy to assemble since you'll only need a couple of tools and screws.  
The idea is pretty simple, so I spent the next couple hours researching the rack standards and all of its specifics and came out with this:  
- For standard server equipment we'll need to build a 19" rack (483mm), thats how wide the rack is from post to post
- The servers have to be mounted into vertical rails with M5 clip nuts, these are present both in the front and back of the rack
- There isn't a defined standard depth, but I decided to arbitrarily use 1m, this may change in the future    
These are just some highlights on the general idea of the rack, most of the time I spent looking at the specific measurements so I could translate all of this into CAD later. All the info about the server rack measurements can be found in the [EIA-310 standard](https://qsupport.quantum.com/kb/flare/Content/Myriad/DocSite/Topics/PDFs/EIA-Std-RS310-1968-Ltr-8p.pdf).
  
The rest of the time, around 4 hours, I spent modeling all of this into CAD.  
![](https://fabricate.hackclub-assets.com/d4bb552720c03c84f24c53d1cee62ade9adf5d2920011548471b9a1aeb6f837b/image-png/imagen.png)
![](https://fabricate.hackclub-assets.com/5704425af7d8ecd754c812227946e4505867df487926218fffa89e3fb51f324e/image-png/Rack.png)  

For the time being I think I accomplished the bare minimum for this project, a working functional rack. So what's next?  
I've got a list of ideas I'd like to elaborate on next:
- Wheel mechanism
- Cheaper custom rails (official ones are very expensive)
- Custom lighting
- Enclosure?

**Total time spent: 6h 30m**

# November 20, 2026: Update cad model, add options, remove wheel mechanism
<!-- fabricate:entry 3528 -->

Since the last journal, I've added a couple of qol features into the design. Now you can select the type of rack you wish to build, and a new model matching your choices will be generated. I want to look further into auto generating drawings for the design, but given the simplicity of the construction process (cutting and screwing 6 wood posts together) I might drop this idea in favor of simple building instructions.

**Rack type**

![](https://fabricate.hackclub-assets.com/313e4b4960f87103ba5241924903add7576e037aa48d58f303ebf6ee55380b1a/image-png/imagen.png)

**Drawing**

![](https://fabricate.hackclub-assets.com/417c0902de47f1e6ea39d2909d1e11999121efab879a407d2036e91e86d58959/image-png/imagen.png)

I've also modeled a sketch of one of my servers for demonstration. It's a Proliant 2U DL380 9th gen.

![](https://fabricate.hackclub-assets.com/ed004eb0d55c359bca9aa7cf1f28f9aec7700cb5b320fdb143eb75c6ba7120fb/image-png/Assembly%201.png)

![](https://fabricate.hackclub-assets.com/69779c8fce6bb4d44d7e76e65aaac6c064acd586176c52ca6a64627bc3bd4c51/image-png/Assembly%201%281%29.png)

_(It's dumb and simple, but I thought it'd be cool)_

As for right now, I'm working on the remaining features and, most importantly, accessibility for the design. This is so anyone can build the rack with whatever needs they have. If you have restricted space or bigger needs than the default design, you should be able to use the onshape design to generate a rack tailored to your needs.

Last but not least, unfortunately, I've come to the conclusion that the wheel mechanism is too complex for the cheap price point the project aims for and is vastly out of my capabilities. The idea was to have a set of wheels hidden underneath the rack that could be retracted into lifting the rack and move it when necessary and then hidden again when lowering the rack, the space underneath the rack is really small and constrained to the dimensions of the wood posts, leaving no space for commercial lift wheels and no space for custom ones or at least not any I could think of. This was a very ambitious idea but still it was fun to try.

Anyway, this doesn't mean the rack can't have wheels. Any kind of caster wheels that hold the weight of the servers can be attached and used, it's just that the wheels must have a way to stop and that there will be a small gap between the rack and the floor which is annoying.                                         
.                                                                                                              
_Unrelated but also why is it impossible to have newlines in this journal? So ugly._

**Total time spent: 4h**

# November 26, 2026: More customization options/Cad design tweaks
<!-- fabricate:entry 3949 -->

Added some options, tweaked the old design to be scalable. At this point not much is left to do just the bom, github and drawings. 
_This update took more time into changing old design features that were incompatible with scaling or customization rather than new features._
Whats left for the cad design:
- Custom Rails
- Enclosure
- Some customization options

![](https://fabricate.hackclub-assets.com/17bbe05c7617312a4b806deada8fa30bdc95658d11289b7009b0d0eefc6d7c37/image-png/imagen.png)

**Total time spent: 2h**

# November 30, 2026: Setup github repo!
<!-- fabricate:entry 4249 -->

Got the github repo going! Added the journals and made a description for the project, the later is subject to change until the end of the project. Still have to make a bom but thats gonna get a bit hard given the liberty of materials you can use.

![](https://fabricate.hackclub-assets.com/c40ebea33efd9b16faf1b68666947032536241167ef49f6bdfaf5e578d833679/image-png/imagen.png)
_Funny unecesary long screenshot_

**Total time spent: 42m**

# December 27, 2026: Long time no see! New door, lots of small impovements, bom!
<!-- fabricate:entry 8048 -->

Since the last journal I've had many things going on, and finally can post again! I designed a simple door for the rack, this could be seen in the last post thought I did not include it, also I've forgotten to mention many things I've made or completed. In short here's the things I've added or finished:
- Full enclosure except for the back, the interior walls will be lined with noise absorbing material to mitigate the loud *** servers.
- Simple door with holes for mounting cooling fans, hopefully Noctua ones. Might want to look into dust filters tho might be out of the scope of this project.
- Custom wooden rails, this will make mounting servers orders of magnitude cheaper! Still want to add some sliding functionality!
- Auto calculated total length of the wood posts, needed for the bom.
- Made a preliminary bom, the research took longer than I thought and gave me quite an idea of what I'm still missing to make this a full planned build, it also made me realize the project is getting quite expensive, I'll have to look into that.

On another note, I've had to drop the idea of auto generating drawings/building plans for the rack, this is a bit sad since I hoped to achieve more accessibility with this, but honestly the benefits are not worth the hassle, the rack itself is already stupid simple to build and the assembly is not complex enough to need any kind of drawings. I feel like if anyone is already looking down the path of a diy rack instead of buying one, they probably have the skills to figure it out or are willing to learn them in order to build one. This doesn't mean I won't try to make it easy to build or anything, quite the opposite.

In the subject of pricing, I've realized that thought the core parts of the rack are extremely cheap, just a couple of euros for the wood, the "add-ons" or parts that are not strictly necessary add up to quite the amount, this includes the  side panels, wheels sound absorbing foam, door...
This has made me realize I need to search for cheaper alternatives or some clever solutions since this affects the core objective of the project, an affordable cheap rack. Although I think this objective has been accomplished in a way since the more barebones version of the rack is really cheap and affordable, I would still like to accomplish a better quality or atleast be able to give the option to choose without having to add absurd prices.

That's it for this journal, I hope I remembered to mention everything I had to, thanks for reading along.

![](https://fabricate.hackclub-assets.com/2c054cbca6fb80b8b81ea94d485968eaf6e42f7a0d99ecd47aacce5b874da316/image-png/Final%20Assembly.png)


![](https://fabricate.hackclub-assets.com/e11ab8b6e9f7e636ff0f609589a3498edf859c5623d616c98e9dc3f07fbfff30/image-png/imagen.png)

**Total time spent: 6h 30m**
