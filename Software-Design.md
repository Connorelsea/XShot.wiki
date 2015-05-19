#### View Manager
The View Manager is a singleton object that contains all of the views. If needed in the future, Views will be able to easily access information about each other.

#### View Abstract
A View, which is represented in its purest form by the View Abstract class, is a parent-level display. It can be implemented in many different ways and is most commonly implemented in XShot using a JFrame, such as in View Capture.

#### View Implementations
An implementation of View Abstract, such as View Capture, contains a JFrame object and severely other Swing objects that allow it to build a view. This view just happens to be a JFrame, but for example, if it were to contain equivalent JavaFX classes, that would be okay.

View implementations are stored in [com.elsealabs.xshot.graphics.views](https://github.com/Connorelsea/XShot/tree/master/src/main/java/com/elsealabs/xshot/graphics/views).