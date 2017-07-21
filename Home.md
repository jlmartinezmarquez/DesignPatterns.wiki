Welcome to the _DesignPatterns_ wiki!

Identify when to use a Design pattern:

* **Factory pattern**: When you have to instance several objects not knowing in advance what's the concrete class they belong to, you only know the interface they implement (or the abstract class their classes inherit from).

* **Strategy pattern**: Pretty much the same than before, but invoking a method rather than a constructor

* **Adapter pattern**: When needing to wrap an existing class into an interface, e.g., to be injected to another class to meet DI, assuming that such class doesn't implement any interface.

* **Bridge pattern**: When the implementation of a common method in several classes that implement the same interface needs to be changed not depending on the nature of those classes, but on something else (that will be put on the IBridge-Bridge class).
[More info about Brige Pattern here](https://dotnetcodr.com/2013/07/29/design-patterns-and-practices-in-net-the-bridge-pattern/)

