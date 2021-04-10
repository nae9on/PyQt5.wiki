# Model View Controller

It is a software design pattern originating from Smalltalk and commonly used for developing  GUI's and web applications.

In [Design Patterns](https://doc.qt.io/qt-5/guibooks.html#design-patterns), Gamma et al. write:

> MVC consists of three kinds of objects. The Model is the  application object, the View is its screen presentation, and the  Controller defines the way the user interface reacts to user input.  Before MVC, user interface designs tended to lump these objects  together. MVC decouples them to increase flexibility and reuse.



References

1. [Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
2. [Qt Model/View Programming](https://doc.qt.io/qt-5/model-view-programming.html)

## MVC pattern diagram


## MVC roles

### Model

1. The central component which manages the data, logic and rules of the application.
2. It receives user input from the controller.

### View

1. It manages the presentation of the model to the users in a particular format.
2. Multiple views of the same information are possible. 

### Controller

1. Accepts input and converts it to commands for the model or view.
2. The controller receives the input, optionally validates it and then passes the input to the model.

## Qt Model/View Programming

Qt combines the view and the controller objects resulting in the model/view architecture. In addition it introduces the concept of  *delegate* to allow flexible handling of user input. The advantage of having a delegate in this framework is that it allows the way items of data are rendered and edited to be customized.

Models, views, and delegates communicate with each other using *signals and slots*:

- Signals from the model inform the view about changes to the data held by the data source.
- Signals from the view provide information about the user's interaction with the items being displayed.
- Signals from the delegate are used during editing to tell the model and view about the state of the editor.





