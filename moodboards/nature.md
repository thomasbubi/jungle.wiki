# Nature

## Inspiration
the simplicity combined with a good amount of realism of the vegetation in The Witness is what would be really great to achieve. See some [screenshots](http://the-witness.net/news/media/) and a [video](https://www.youtube.com/watch?v=URjb3RBIe7c) here.
Other games as [Pine](https://www.youtube.com/watch?v=qC6Iejd0fTs) or [Worlds Adrift](https://www.youtube.com/watch?v=uLZU3RdeOCw) are going into the same direction
Although low-poly game assets can be quite charming, e.g. the trees (but not the other plants) in [Stranded Sails](https://www.youtube.com/watch?v=pueQrYsgiAE) aren't that detailed resulting in an overall less detailed look. See the differences between the trees and the palm trees with its modeled leafs that still fit into the low-poly world design. Using textures instead of modeled leafs would be more useful for JUNGLE.

## how to achieve this?
[Romain Durand on Artstation](https://www.artstation.com/artwork/9QGVy) has a quite simple tutorial which can be applied with Blender. On the blog of [Simon Trümpler](https://simonschreibt.de/gat/airborn-trees/) you can find additional information on this.
[This video](https://www.youtube.com/watch?v=8GKes2FYy0E) by [Zach Reinhardt](https://www.youtube.com/channel/UCWWybvw9jnpOdJq_6wTHryA/videos) shows how to create high-poly trees in Blender. This isn't probably the most favorite technique for creating game assets but is interesting anyhow.
[On this post](https://www.artstation.com/artwork/wDN3O) by John Ender you can see the affects of having shadows casted by the leaves. I suppose this would be to heavy for three.js. To achieve a similar effect you have probably to use invisible, low-poly Icospheres (set cast shadow to true and visibility to false). Tips and tricks about generating a CG forest can be found in [this blog post](https://www.gamasutra.com/blogs/DannyWeinbaum/20170216/291658/Art_Tips_for_Building_Forests.php) by Danny Weinbaum
A lot more articles and tutorials on this topic can be found at [Polycount](http://wiki.polycount.com/wiki/Foliage)

I found three articles explaining it further:
* [The Witness blog posts [June 2011](http://the-witness.net/news/2011/06/witness-trees/) and [June 2013](http://the-witness.net/news/2013/06/2157/)
* [On a Quest to do the foliage from the Witness](https://forum.unity.com/threads/beginner-in-graphics-on-a-quest-to-do-the-foliage-from-the-witness.518842/) from the Unity forum

What else?
* [This Stackoverflow post](https://stackoverflow.com/questions/41638745/how-does-the-clone-method-in-three-js-save-memory) explains Instancing, [this one](https://stackoverflow.com/questions/41880864/how-to-use-three-js-instancedbuffergeometry-instancedbufferattribute) how to use it
* [this module](https://github.com/pailhead/three-instanced-mesh) helps with instancing (see [this forum post](https://discourse.threejs.org/t/instanced-rendering-with-obj-model/3481) and [the explanation](https://medium.com/@pailhead011/instancing-with-three-js-36b4b62bc127) what the module does)
* Interesting [forest demo](http://montegnies.net/projects/pinede.html) by Maxime Montegnies
* Bug reports: https://github.com/mrdoob/three.js/issues/12964 and https://stackoverflow.com/questions/47865882/three-js-doubleside-material-same-lightning

