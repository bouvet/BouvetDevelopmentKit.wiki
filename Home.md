![Header.png](https://github.com/bouvet/BouvetDevelopmentKit/wiki/images/Header.png)

# Bouvet Development Kit

Bouvet Development Kit (BDK) is a light-weight alternative to MRTK that simplifies and optimizes the development process of applications and reduces build times and compile times when developing for the HoloLens 2.

Fast facts about BDK:

- It is built for Unity 2020.3.x.
- It only works for HoloLens 2.
- It has a lightweight hand-tracking implementation, voice recognition and gaze implementation.
- It gives the developer access to the tools needed to fully customize AR application for the HoloLens.
- It reduces the build times for HoloLens applications from around 10 minutes to 2 minutes.

<!--
## Goal?

- Decrease wait time for building applications, thereby increasing efficiency.
- Reducing the compile time for context change and project opening/initialization.
- Make it simpler and faster to create mockups.
-->

## Trying it out

To get started using BDK, check out the [getting started](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Getting-Started) page. Make sure to include the [BDK Essentials](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Essentials) in your project to start building up your application.

## Contributing

We would be delighted if you would like to contribute to BDK. Have a look at the [Contributors guide](https://github.com/bouvet/BouvetDevelopmentKit/blob/main/CONTRIBUTING.md) and feel free to browse through the wiki to learn the basics of how BDK works. 
You can start with the overview of the [Software Architecture](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Architecture) of BDK, or have a look at the [Input Manager](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Manager) and [Input Settings](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Input-Settings).
We would also love to have more prefabs and functionalities added to the [BKD Essentials](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Essentials)
If you want to get right into testing the BDK check out the description of the [BDK HoloLens 2 Prefab](https://github.com/bouvet/BouvetDevelopmentKit/wiki/BDK-Hololens-2-Prefab).

<!--

## Terminology

- Hololens: The HoloLens object in the scene. It has a Camera, AudioListener as well as a few custom scripts.
- InputManager: The main class that a developer **_must_** use when using BDK. This holds all necessary events and updates.
- InputSettings: The class that toggles which functionality exists in the application.
- InputSource: A class that holds a reference to all the different variables in an input source. There is only one of each input source.

## TL;DR

Bouvet Development Kit replaces MRTK. To get started:

1. Create a new scene and delete the camera.
2. Add the [BDK Hololens 2 Prefab](BDK-Hololens-2-Prefab) to the scene.
3. Use the class [InputSettings](InputSettings) on the child object InputManager to select what functionality is needed. The [Functionality Creator](Functionality-Creator) script will generate the necessary prefabs.
4. Use any examples/prefabs that you need. Prefabs are in the Prefabs folder and example scripts in Scripts/Runtime/Examples.
5. For your custom scripts: only access BDK using the events and public functions found in [InputManager](InputManager). Either connect your scripts directly or save a reference to InputManager.Instance in the start method (NOT AWAKE).
6. For debugging and using testing the application directly in the Unity Editor, read [BdkLogger](Helper-classes#BdkLogger), [WASDMovement](BDK-Hololens-2-Prefab#WASDMovement) and [MouseInteractions](BDK-Hololens-2-Prefab#MouseInteractions)

-->
