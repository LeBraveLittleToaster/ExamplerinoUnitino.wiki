# Unity Events vs C# Events
The Unity Event System is build towards UI and is not directly comparable to the event system from C# itself, which is described here.

## Why use it
In Unity, you normally let scripts communicate via a reference that is linked in the editor or references via the GameObject.Find function. You then call the approriated methods. This leads to high coupling and a hard to refactor codebase. Especially renaming or copying of gameobjects and their components are a big problem.
This issue could not be resolved, but reduced by the c# event system. The system is built as a subscrib pattern, equal to a newsletter.

## The publisher side
A script, that want to make publish an event defines it in is class with the two lines of code:

```
public class SomePublisher : MonoBehaviour {
   public delegate void OnSomeEvent(string parameter1, int parameter2); //paramters of this delegate can be changed to your events needs
   public static OnSomeEvent onSomeEvent;
}
```
This event can then be invoked (published) by calling:

```
onSomeEvent?.Invoke("some string", 1234);
```