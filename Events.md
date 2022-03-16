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
   public static event OnSomeEvent onSomeEvent;
}
```
This event can then be invoked (published) by calling:

```
onSomeEvent?.Invoke("some string", 1234);
```

1..n consumer(s) can then subscribe to the event by registering a function with the same signature, which is called when the event is published.

The event is registered by calling:

```
public class SomeSubscriber : MonoBehaviour  {

   public void Awake(){
       SomePublisher.onSomeEvent += OnSomeEventCallbackFunc; //subscribe
   }

   void OnDisable(){
       SomePublisher.onSomeEvent -= OnSomeEventCallbackFunc; //unsubscribe if disabled or destroyed
   }

   public void OnSomeEventCallbackFunc(String p1, int p2){
       //do something with the result, function is called when event published
   }
}
```