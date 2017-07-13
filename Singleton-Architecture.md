Singletons are an object-oriented programming concept which permits only one instance of a class to exist, and be accessed globally.

This is often the case in FRC software (for example, we have only one shooter, and many other classes need access to it). For this reason, in 2017, we decided to architect our code around singletons. This allows us to keep data globally accessible, yet still owned by a specific class (and controlled with getters/setters).

In Java, the singleton idiom has three main components:

1. Each singleton class contains a single object of the same type as the class
2. Each singleton class must make its constructor private
3. Each singleton class must implement a static "getInstance()"

Implementation is also very easy. Just add this snippet to any class.

```Java
// Singleton
private static Drive instance;

public static Drive getInstance() {
    if(instance == null)
        instance = new DriveTrain();

    return instance;
}
```

In software, to access data associated with the class, the Class.getInstance() method is used. Then, using the returned reference, the class's methods can be called.

```Java
Class.getInstance().update()
```

