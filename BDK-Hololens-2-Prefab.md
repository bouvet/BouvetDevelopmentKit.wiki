# Overview of prefab

The BDK Hololens 2 Prefab includes all the fundamental components of BDK. To make an application with BDK on HoloLens 2, all you need is to add this prefab to the scene. You then have to set the variables in the InputSettings script (in the inspector) and the FunctionalityCreator will generate the functionality for you. BDK Hololens 2 Prefab consists of two child objects: Hololens and InputManager. We will go through both of these below.

![image.png](images/image-a2acdcb9-8f97-4cec-ac1c-b969b50b6a43.png)


## InputManager object
Lets start with the InputManager object. This holds the basis for all the interaction functionality in BDK. 

### InputManager

[Input Manager](Input-Manager) is the class that the developer uses to access the different input methods from the HoloLens 2.

### InputSettings

[InputSettings](Input-Settings) is the class the developer uses to change which input sources and functionality is part of the application.

### FunctionalityCreator

[Functionality Creator](Functionality-Creator) is the class that creates and destroys prefabs based on the settings set in InputSettings.

### SpatialCoordinateSystemAccess

Many of the fundamental classes in Bouvet Development Kit require the SpatialCoordinateSystem to get access to input data from the HoloLens. Instead of generating this variable for each individual input source, this is instead generated as a static function accessible to all the different input sources in BDK.

### CursorManager
Cursor manager keeps control of which cursors should be active at any given time. 

## Hololens object

Next is the Hololens object. The Hololens object has a normal Camera component and an Audio Listener. This camera is the users view into the application. This has been predefined to cull clear flags and work properly with the HoloLens. The Audio Listener component allows the user to hear audio played in the application. The application should only have this one Camera and this one Audio Listener. The Hololens object also holds a few custom scripts. Lets go over these.

### HololensTransformUpdate

The HololensTransformUpdate script updates the position, rotation and forward vector of the Hololens each frame. Once it has updated these variables to its [Input Source](Structs-and-enums#InputSource) it invokes the [OnHololensTransformUpdated](Input-Manager#OnHololensTransformUpdated) event. This script is added dynamically by the input manager.

### MouseInteractions

MouseInteractions is a script that allows the developer to test certain functionality in the Unity Editor without having to build to the HoloLens. The MouseInteractions simulate the HoloLens as well as the right hand Interaction Beam. The controls and actions that can be done are listed below:

- RMB (hold): Holding the Right Mouse Button allows rotating the camera around the Y-axis and X-axis.
- LMB (click): Clicking the Left Mouse Button calls the [InvokeTapped](Input-Manager#InvokeTapped) function in [InputManager](Input-Manager). This is a great way to test buttons that can be Air Tapped.
- LMB(hold): Holding the Left Mouse Button calls the [InvokeInputDown](Input-Manager#InvokeInputDown) function in [InputManager](Input-Manager) as well as the BeginInteraction function if the user is looking at an Interactable object. As long as the button is held, it will also update this Interactable object. Upon release MouseInteractions invokes the [InvokeInputUp](Input-Manager#InvokeInputUp) event. This is a great way to test grabbing and moving around objects directly in the Unity Editor.

### WASDMovement

The WASDMovement script allows the developer to "fly" the Hololens/Camera around the scene in Unity Play mode by using the WASD keys. This simulates moving around a room. This is obviously working with the rotation "generated" by MouseInteraction. The controls and their responding actions are listed below:

- W: Move camera forward.
- S: Move camera backwards.
- A: Move camera left.
- D: Move camera right.

### TrackedPoseDriver
Required component to track the HoloLens in the new XR Plug-in Management system.