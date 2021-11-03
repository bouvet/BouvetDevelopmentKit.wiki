# Bouvet Development Kit

|**Contents:**
|---------------------------------------------------------
| [Why?](#why)
| [Goal?](#goal)
| [How to add BTK to Unity?](#how-to-add-btk-to-unity)
| [How to add samples?](#how-to-add-samples)
| [Where to start?](#where-to-start)
| [Terminology](#terminology)
| [TL;DR;](#tldr)

## Why?

Bouvet Development Kit (BDK) is developed as an alternative to using Mixed Reality Toolkit (MRTK), which is a fairly demanding software used for the development of Augmented Reality applications to the HoloLens and HoloLens 2. BDK is a light-weight alternative to MRTK that simplifies and optimizes the development process of applications and reduces build times and compile times for developing on the HoloLens.

Fast facts:

- BTK is built for Unity 2020.4.x.
- BTK only works for HoloLens 2.
- BTK has a lightweight hand-tracking implementation, voice recognition and gaze implementation.
- BTK gives the developer access to the tools needed to make an AR application for the HoloLens.
- Reduces the build times for HoloLens applications from around 10 minutes to 2 minutes (from Unity starts building until the app is open on the HoloLens).

## Goal?

- Decrease wait time for building applications, thereby increasing efficiency.
- Reducing the compile time for context change and project opening/initialization.
- Make it simpler and faster to create mockups.

## How to add BTK to Unity?

Check out the [Readme](../../blob/main/README.md)

## How to add samples?

You can see how to add samples by checking out [Samples](../Samples).

## Where to start?

You can start with the overview of the [Software Architecture](../Architecture) of BTK.

Alternatively you can look at the classes from the [Examples](../Examples) package.

If you want to get right into testing the toolkit check out the description of the [BTK HoloLens 2 Prefab](../BTK-Hololens-2-Prefab).

## Terminology

- Hololens: The HoloLens object in the scene. It has a Camera, AudioListener as well as a few custom scripts.
- InputManager: The main class that a developer **_must_** use when using BTK. This holds all necessary events and updates.
- InputSettings: The class that toggles which functionality exists in the application.
- InputSource: A class that holds a reference to all the different variables in an input source. There is only one of each input source.

## TL;DR;

Bouvet Toolkit replaces MRTK. To get started:

1. Create a new scene and delete the camera.
2. Add the [BTK Hololens 2 Prefab](../BTK-Hololens-2-Prefab) to the scene.
3. Use the class [InputSettings](../InputSettings) on the child object InputManager to select what functionality is needed. The [Functionality Creator](../Functionality-Creator) script will generate the necessary prefabs.
4. Use any examples/prefabs found to in the prefabs folder that you need.
5. For your custom scripts: only access BTK using the events and public functions found in [InputManager](../InputManager). Either connect your scripts directly or save a reference to InputManager.Instance in the start method (NOT AWAKE).
6. For debugging and using testing the application directly in the Unity Editor, read [BdkLogger](../Helper-classes#BdkLogger), [WASDMovement](../BTK-Hololens-2-Prefab#WASDMovement) and [MouseInteractions](../BTK-Hololens-2-Prefab#MouseInteractions)
