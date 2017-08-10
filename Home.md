Welcome to the _DesignPatterns_ wiki!

Identify when to use a Design pattern:

* **Singleton pattern**: When you need a unique instance of an object, taking in consideration of not breaking Single Responsability and that by default it's not thread safe (and we are developing Web Sites here).
[More info about how to implement Singleton in .NET for web sites](https://dotnetcodr.com/2013/05/09/design-patterns-and-practices-in-net-the-singleton-pattern/)

* **Factory pattern**: When you have to instance several objects not knowing in advance what's the concrete class they belong to, you only know the interface they implement (or the abstract class their classes inherit from).

* **Strategy pattern**: Pretty much the same than before, but invoking a method rather than a constructor

* **Adapter pattern**: When needing to wrap an existing class into an interface, e.g., to be injected to another class to meet DI, assuming that such class doesn't implement any interface.

* **Bridge pattern**: When the implementation of a common method in several classes that implement the same interface needs to be changed not depending on the nature of those classes, but on something else (that will be put on the IBridge-Bridge class).
[More info about Brige Pattern here](https://dotnetcodr.com/2013/07/29/design-patterns-and-practices-in-net-the-bridge-pattern/)

* **Chain of Responsability Pattern**: When having a collection of a certain number of items and every item decides what to do with itself, rather than being a thing decided when looking at the collection from above. This pattern basically saves you a loop, the kind of: break the look if I got what I was looking for

* **Composite Pattern**: When having things that can be grouped and move logic inside that group (composite) class

* **Decorator pattern**: When needing to extend functionality for a class

* **Facade pattern**: When having a complex system with loads of methods, many of then you don't need to use. Or when wanting to hide legacy poorly written code that you want to hide behind an interface.

* **Iterator pattern**: When needing to iterate through a collection of items not wanting to expose some of its methods and properties

* **Mediator pattern**: When needing to communicate two or more objects

* **Observer pattern**: Notify the change of state to a number of objects when the state of certain objects change

* **State pattern**: When the same object has a different behaviour depending on its state. To avoid switch conditionals checking the state of the object and acting according to it. Useful for when the object can change from some states to certain ones, but not to the rest of them.

* **Template method pattern**: When needing to define a strict algorithm on an abstract class, so all the classes inheriting from that one just implement the different steps of the Template method, but not the method itself as it has the same steps and on the same order in every subclass.