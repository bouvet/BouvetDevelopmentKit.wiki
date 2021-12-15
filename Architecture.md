Bouvet Development Kit has an architecture separated editor and runtime. In the editor, the user toggles features in the [InputSettings](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Settings) script and the Functionality creator adds and removes the relevant game objects to the scene. When the application starts, the [InputManager](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager) class sets up the different input methods. During runtime these input methods call events in Input Manager when their call-parameters are met. The user listens to these events in Input Manager.
![image.png](images/arc-dark.png)

There are several the [Structs](Structs-and-enums) and [Helper classes](Helper-classes) as well. See [SpatialMappingObserver](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Spatial-Mapping) to see how BDK deals with spatial mapping.

## Application starts - InputManager

[InputManager](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager) is the main class of the application and is the access point for the developer to get access to the different input methods and attach their own classes to the action listeners of BDK.

[InputManager](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager) has a reference to [InputSettings](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Settings) which can be changed in the Inspector and the user can toggle which input methods should be active:

![image.png](images/image-6c4c4d27-4cbc-44d0-8738-897690fdf804.png)

Based on the input the developer inputs, InputManager will set up the different input methods: Hand tracking, voice recognition and eye tracking.

### Hand tracking

Based on the settings in InputSettings, InputManager can set up hand tracking. Here is a short description of the different classes set up:

- HandGestureListener: This class **calls** many of the event functions for dealing with hand tracking input. It also sets up HandJointController.
- HandJointController: This class updates each individual joints in both hands each frame.

If hand tracking is enabled in InputSettings these three classes will trigger the following events from InputManager if their requirements are met:

- [OnSourceFound](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onsourcefound)
- [OnSourceLost](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onsourcelost)
- [OnInputUp](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#oninputup)
- [OnInputUpdated](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#oninputupdated)
- [OnInputDown](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#oninputdown)
- [OnManipulationStarted](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onmanipulationstarted)
- [OnManipulationUpdated](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onmanipulationupdated)
- [OnManipulationEnded](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onmanipulationended)
- [OnProximityStarted](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onproximitystarted)
- [OnProximityUpdated](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onproximityupdated)
- [OnProximityEnded](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onproximityended)

Each of these events contains an [InputSource](Structs-and-enums#InputSource) as part of their parameters.

### Voice recognition

Based on the settings in InputSettings, InputManager can set up voice recognition. Here is a short description of the class set up:

- KeywordListener: This class calls the event functions for dealing with voice input. It holds a ConcurrentDictionary that holds the key phrases and their connected action. It listens for voice input and responds in kind.

If voice recognition is enabled and a command is recognized, the KeywordListener will invoke the corresponding action and trigger the following event:

- [OnPhraseRecognized](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onphraserecognized)

This event contains an [InputSource](Structs-and-enums#InputSource) as part of its parameters.

### Eye tracking

Based on the settings in InputSettings can set up eye tracking. Here is a short description of the different classes set up:

- EyeGazeListener: This class calls the event functions for dealing with eye tracking input.

If eye tracking is enabled and the eyes are properly calibrated, the EyeGazeListener will invoke the corresponding actions and trigger the following event:

- [OnGazeEnter](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#ongazeenter)
- [OnGazeUpdate](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#ongazeupdate)
- [OnGazeExit](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#ongazeexit)

Each of these events contains an [InputSource](Structs-and-enums#InputSource) as part of their parameters.

### Head tracking

Based on the settings in InputSettings, head tracking functionality will be enabled. If head tracking is enabled, a script called HololensTransformUpdate is added to the HoloLens gameobject. This script will call the following event in InputManager:

- [OnHololensTransformUpdated](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager#onhololenstransformupdated)

This event contains an [InputSource](Structs-and-enums#InputSource) as part of its parameters.
