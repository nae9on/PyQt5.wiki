# Model View Controller

It is a software design pattern commonly used for developing  GUI's and web applications.

References

1. [Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
2. [Qt Model/View Programming](https://doc.qt.io/qt-5/model-view-programming.html)

## MVC pattern diagram


## MVC roles

### Model

1. The central component which manages the data, logic and rules of the application.
2.  It receives user input from the controller.

### View

1. It manages the presentation of the model to the users in a particular format.
2. Multiple views of the same information are possible. 

### Controller

1. Accepts input and converts it to commands for the model or view.
2. The controller receives the input, optionally validates it and then passes the input to the model.