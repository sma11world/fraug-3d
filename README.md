# fraug-3d

**fraug**, the clay frog, as a rigged 3D character. Pose him, animate him, put him in
your game.

| | |
|---|---|
| ![fraug with his hands up](images/fraug.png) | ![Clay fraug waving, one hand on his hip](images/clay.png) |
| The original fraug | Clay fraug, with rubber hose arms and legs |

## Files

**Clay fraug**

| File | For | What's in it |
|---|---|---|
| [`fraug-clay.blend`](fraug-clay.blend) | Blender | Full rig with bendy limbs, wiggle, clay material, lights, camera, animation |
| [`fraug-clay.glb`](fraug-clay.glb) | Web, Godot, three.js | 52-bone skeleton with the animation |
| [`fraug-clay.fbx`](fraug-clay.fbx) | Unity, Unreal, Maya | 52-bone skeleton with the animation |

930 points before smoothing, about 33,000 triangles in the GLB and FBX. He is about 1.3 meters tall.

![Clay fraug from the front, three-quarter, side and back](images/turnaround.png)

**More fraugs:** the [`models`](models) folder has other versions of him, each with a picture and a short
description.

**The original fraug**

| File | For | What's in it |
|---|---|---|
| [`fraug.blend`](fraug.blend) | Blender | Full rig with controls, materials, lights, camera, animation |
| [`fraug.glb`](fraug.glb) | Web, Godot, three.js | 60-bone skeleton with the animation |
| [`fraug.fbx`](fraug.fbx) | Unity, Unreal, Maya | 60-bone skeleton with the animation |

One mesh, about 43,000 triangles, plain colors, no textures. He is about 7.5 meters tall, so scale him
down if you need him life-size.

Both were made in Blender 5.0. The original also opens in 4.5, with a warning that it comes from a
newer version. No add-ons are needed.

## Pose clay fraug

Open `fraug-clay.blend`, click the rig and switch to **Pose Mode**.

| Move | Bone |
|---|---|
| Whole body | `root` |
| Bend and lean | `hips`, `spine`, `chest`, `head` |
| Hands and feet | `hand_ctrl.L` / `.R`, `foot_ctrl.L` / `.R` |
| Bow an arm or leg | `arm_bend1`, `arm_bend2`, `leg_bend1`, `leg_bend2`. The limb passes through both; pull them opposite ways for an S |
| Eyes | `look` |
| Belly, fingers, toes | `belly`, `thumb`, `finger1` to `finger3`, `toe1` to `toe3` |

- **Squash and stretch:** scale the whole rig in Object Mode.
- **Wiggle:** arms, legs and belly jiggle between poses. The `wiggle` slider is on the rig, under Object
  Properties > Custom Properties. After changing poses, open the text `wiggle.py` and press **Run**.
- He comes with a 96-frame jump and wave that loops. To start from a clean pose, unlink the action on
  the rig, then select all bones and press `Alt+G`, `Alt+R`, `Alt+S`.
- His mouth doesn't open.

## Pose the original

Open `fraug.blend`, click the rig and switch to **Pose Mode**.

| Move | Bone |
|---|---|
| Whole body | `c_root_master.x`, or `c_traj` to move him around the scene |
| Bend the back | `c_spine_01.x`, `c_spine_02.x`, `c_spine_03.x` |
| Neck and head | `c_neck.x`, `c_head.x` |
| Hands and feet | `c_hand_ik.l` / `.r`, `c_foot_ik.l` / `.r` |
| Elbows and knees | `c_arms_pole.l` / `.r`, `c_leg_pole.l` / `.r` |
| Fingers | `c_thumb…`, `c_index…`, `c_middle…`, `c_ring…` |

Arms start in IK: move the hand and the arm follows. To rotate the arm bones yourself, select
`c_hand_ik` and set its `ik_fk_switch` property to 1 (press `N`, then Item > Properties).

His mouth and eyes don't have controls: they move with the head.

He comes with a 134-frame jump. To start from a clean pose, unlink the action on the rig, then select
all bones and press `Alt+G`, `Alt+R`, `Alt+S`.

## License

[CC BY 4.0](LICENSE). Use him, change him, sell what you make. Credit **"fraug"** with a link to this
repository.

## More fraug

- [fraug](https://github.com/sma11world/fraug): turns characters into profile pictures and memes
- [fraug-skin](https://github.com/sma11world/fraug-skin): ask Claude for a fraug
