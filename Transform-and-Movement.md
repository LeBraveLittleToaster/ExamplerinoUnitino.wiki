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