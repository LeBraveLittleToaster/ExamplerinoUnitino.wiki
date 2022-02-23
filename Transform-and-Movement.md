# Transform Component

The transform component is the only component that is per default assigned to any Gameobject in Unity.
There are three properties:
1. Position: x-y-z-Coordinates where the object is in the local space
1. Rotattion: Quaternion (Vector4) that represents the rotation of the object
1. Scale: The scale (general how big is an object) on each individual axis

## Local vs World Space

In Unity, each transform in in the local space of its corresponding parent (check the hierachy window in the editor for parent-child relations). That means, if a parent is at Vecto3(1,2,3), and the child at Vector3(0,1,0), then the child is at local space (0,1,0) and world space (1,3,3) (combined all parents above until the root node of the hierachy = world space position). So if you move the parent node, the child node will stay in the same relative (local) space, but will move in world space.

## Quaternions

If you represent rotation via a Vector3, then a phenomenon called "Gimbal Lock" ( https://de.wikipedia.org/wiki/Gimbal_Lock ) can occur. To prevent this, Unity uses a Quaternion (Vector4 with special behaviour) to represent the rotation. Checkout this video for a visual explanation: https://www.youtube.com/watch?v=1yoFjjJRnLY

## Movement and Time.deltaTime

Generally, movement in most gameengines are a frame by frame process. So you move an object by x-units on an axis per frame. This leads to a faster movement on machines that can produce more frames per seconds. Obviously this is not what you want.
To counteract this behaviour, you can use the frametime, the time that one frame needs to be calculated and shown, to smooth out the movement. To understand what is meant, look at the following example:

PC_A = 60 frames per second
PC_B = 30 frames per second
object at (0,0,0)
movement vector = (1,0,0)

```
Result after one second (wrong approach):
PC_A => 60 * (1,0,0) + (0,0,0) => (60,0,0)
PC_A => 30 * (1,0,0) + (0,0,0) => (30,0,0)
```
We now use the Time.deltaTime from Unity, which is the time the last frame needed to compute and multiply that in our equation. For simplicity we assume that our frames are all exactly the same length and our fps has no fluctuation. This leads to _Time.deltaTime = 1/fps_ for one second of computation.

So PC_A_delta = 1/60 and PC_B_delta = 1/30

```
Result after one second (correct approach):
PC_A => 60 * 1/60 * (1,0,0) + (0,0,0) => (1,0,0)
PC_A => 30 * 1/30 * (1,0,0) + (0,0,0) => (1,0,0)
```

This now leads to two effects, first we have eliminated the effect of fps (in real world is still a fraction due to flucatuating fps, but it can be ignored). In addition, our movement vector can be interpretate as the direction you move that can simply be scaled by an constant to determine the length and so the speed with a linear relation.

## Movement in Code

With the section above, you should now be able to understand the following code sample, that is used in many Unity situations:

```
public float speed = 2;```
   void Update()```
   {
      // Moves the object forward at two units per second.
      transform.Translate(new Vector3(1,0,0) * speed * Time.deltaTime);
   }
```
The example is taken from this great article that extends the here written translation method, check it out here: https://gamedevbeginner.com/how-to-move-objects-in-unity/#camera_relative_movement
