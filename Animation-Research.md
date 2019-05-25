`If you can animate walk well, you can animate well.`  
`Animation, it’s all about timing and spacing.`

# Two solution for animation system

If we decide to make a 2D game, the animation system get 2 different solution
## Key frame
1. Prepare a png file contain every key frame.(Combined by each frame of Photoshop frame animation)
1. Generate a sprite with this png file, then cut it with Unity tool into separate key frame.
1. Modify key frame position to generate a natural key frame animation.
### Pros: 
- Animation can be customized every frame.
- Add more emotional behavior.
### Cons: 
- Heavy art work load(paint each frame).
- High requirement for art.
- Alignment of each frame.
## Skeleton system
1. Install 2D Animation Package in Package manager.
1. Add a sprite with properly separated sprite png.
1. Edit the sprite in sprite editor.
1. In Skinning Editor, add Bones, generate Geometry and Weights, take [2D Animation Manual](https://docs.unity3d.com/Packages/com.unity.2d.animation@1.0/manual/index.html) as reference
1. **In scene:** Create empty object and assign the sprite to it.
1. Add 2D skins components.
1. Create Bones.
1. Add Animator, then assign a new Animation Controller to it.
1. Create a new animation, assign a new animation to it.
1. Press record icon(red round icon).
1. Edit the bone behavior in each frame.
1. Save the empty object as a prefab.
### Pros:
- Animation is easy to generate.
- Define skeleton transform is easy.
- Only need one frame for png source file.
### Cons:
- Animation cannot be further customized.
- The bone behavior still require many patient and hard work.

## Conclusion
As for a 2D game in Game-jam project, the skeleton animation is a better choice for a demo. If there is more time, we can try something more for a better animation