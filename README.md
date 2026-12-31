# fraug-3d

**fraug**, the clay frog, as a rigged 3D character. Pose him, animate him, put him in
your game.

| | |
|---|---|
| ![fraug with his hands up](images/fraug.png) | ![The new fraug in gray clay: front, three-quarter, side and back](images/turnaround.png) |
| The original fraug, in the files below | The new fraug, in gray clay (picture only) |

## Files

| File | For | What's in it |
|---|---|---|
| [`fraug.blend`](fraug.blend) | Blender | Full rig with controls, materials, lights, camera, animation |
| [`fraug.glb`](fraug.glb) | Web, Godot, three.js | 60-bone skeleton with the animation |
| [`fraug.fbx`](fraug.fbx) | Unity, Unreal, Maya | 60-bone skeleton with the animation |

One mesh, about 43,000 triangles, plain colors, no textures. He is about 7.5 meters tall, so scale him
down if you need him life-size.

Made in Blender 5.0. It also opens in 4.5, with a warning that it comes from a newer version. No
add-ons are needed.

## Pose him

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
