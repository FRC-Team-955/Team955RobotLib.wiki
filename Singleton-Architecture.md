Singletons are an object-oriented programming concept which permits only one instance of a class to exist, and be accessed globally.

This is often the case in FRC software (for example, we have only one shooter, and many other classes need access to it). For this reason, in 2017, we decided to architect our code around singletons. This allows us to keep data globally accessible, yet still owned by a specific class (and controlled with getters/setters).

In Java, the singleton idiom has three main components:

Each singleton class contains a single object of the same type as the class
Each singleton class must make its constructor private
Each singleton class must implement a static "getInstance()" method
This method instantiates the object in if it does not yet exist, and returns a reference to it.
In software, to access data associated with the class, the Class.getInstance() method is used. Then, using the returned reference, the class's methods can be called.

Class.getInstance().update()