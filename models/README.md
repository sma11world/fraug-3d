# More fraugs

Every 3D fraug here has the same rig and the same bones, so what you make for one works on the others with
small changes to the poses. They jump and wave; fraug-painted walks and blinks.

| | Name | What he's like |
|---|---|---|
| <img src="../images/clay.png" width="200" alt="Clay fraug waving"> | [**fraug-clay**](../README.md) | The slim one. His files are on the main page |
| <img src="fraug-smooth/fraug-smooth.png" width="200" alt="Smooth fraug waving"> | [**fraug-smooth**](fraug-smooth) | The slim one with a softer mouth: a shallow crease in place of a deep line. The same on both sides. Handmade clay |
| <img src="fraug-chubby/fraug-chubby.png" width="200" alt="Chubby fraug waving"> | [**fraug-chubby**](fraug-chubby) | The same head on a round, pear-shaped body, with thicker legs and chunkier fingers. Matte, handmade clay |
| <img src="fraug-wormhole/fraug-wormhole.png" width="200" alt="Wormhole fraug waving"> | [**fraug-wormhole**](fraug-wormhole) | The tall one. Long legs, big wide-set eyes, a low belly and a brighter green. Handmade clay |
| <img src="fraug-chunky/fraug-chunky.png" width="200" alt="Chunky fraug waving"> | [**fraug-chunky**](fraug-chunky) | The sticker one. A wide head, a thick lip over a long flat mouth, blobby pupils, sturdy legs and arms that are their own pieces of clay. Always deadpan |
| <img src="fraug-painted/fraug-painted.png" width="200" alt="Painted fraug walking"> | [**fraug-painted**](fraug-painted) | The closest to his pictures. The chunky one with his own pictures as his skin, with eyelids and a walk that loops |

Each of these folders has a `.blend` for Blender with the full rig, and a `.glb` and `.fbx` with a 52-bone
skeleton for the web and games. The handmade clay surface is only in the `.blend`; the other two have
plain colors.

fraug-painted is different: his skin is a picture, so he looks the same in all three files. The light is
already in the picture, so show him without lights (unlit). He has 4 more bones, for his eyelids.

In Blender, use the `.blend`: its FBX importer locks the limb bones together, so the arms and legs of
the `.fbx` don't stretch there.

How to pose them: [Pose clay fraug](../README.md#pose-clay-fraug).

## Drawn fraugs

Flat drawings made with Blender's Grease Pencil, in marker scribbles with a thick black outline that
wiggles. They have no bones, and you only see them from the front.

| | Name | What he's like |
|---|---|---|
| <img src="fraug-grease-pencil/fraug-grease-pencil.gif" width="200" alt="Drawn fraug standing, his outline wiggling"> | [**fraug-grease-pencil**](fraug-grease-pencil) | The full body, drawn from the chunky fraug's front picture |
| <img src="fraug-grease-pencil-pfp/fraug-grease-pencil-pfp.gif" width="200" alt="Drawn fraug, head and shoulders, his outline wiggling"> | [**fraug-grease-pencil-pfp**](fraug-grease-pencil-pfp) | Head and shoulders, drawn from his profile picture |

Each folder has a `.blend`, a still `.png` and a looping `.gif`. In the `.blend` (made in Blender 5.0)
every pen stroke is separate, in named layers. Press play to see the wiggle: it is the **Noise** modifier,
and it only moves the black outlines, never his mouth or pupils. The grain is in the compositor, on the
node labeled "grain strength".
