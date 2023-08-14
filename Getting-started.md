## Installation via Git in UPM

Open the Unity package manager and navigate to _"Add package from git URL..."_

 <!-- Add image for add from git thing -->

![Package Manager > + > add from Git URL](./images/upm-git-add.PNG)

Supply the following URL:

`https://github.com/bouvet/BouvetDevelopmentKit.git`

## Setup project settings

1. Go to build settings `(Ctrl + Shift + B)` and switch to the Universal Windows Platform. Set target device to HoloLens and target architecture to ARM64.

2. Next, go into Player Settings and under Other settings there is a setting called `Active Input Handling` that should be set to `Input System Package (New)`.

3. Add `Capabilities` in Player settings, Webcam and Microphone needs to be active for Recording and photo capture to work.

4. Finally, you need to go to the `XR Plug-in Management` tab in the Player Settings and enable `Windows Mixed Reality`.

## Create your scene

To start creating with BDK, you need to add the `BDK Hololens 2 Prefab` ([read more](https://github.com/bouvet/BouvetDevelopmentKit/wiki/BDK-Hololens-2-prefab)) to your scene. You can find it by searching in the packages folder (Packages/Bouvet Development Kit/Prefabs), or by adding the BDK samples through the Package Manager.\
Next, find the `InputManager` game object in the hierarchy of the prefab and enable the input options you would like to use.\
We prefer to use `Use Hand Tracking`, `Allow Manipulation`, and `Use Interaction Beams` as a minimum.

You can now add the `Grabbable`, `Two-Hand-Grabbable` or `Interactable` script to objects in you scene to provide functionality. You can also add [BDK Essentials](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Essentials) to find a few nifty menus and buttons.

_Remmember to add the correct capabilities for what functionality you are accessing, like microphone, webcam, spatialperception etc. You can find it under `Player`-> `Publishing Settings` -> `Capabilities `_

## Building for the HoloLens 2

To build your app, click the `build` button in build settings and create a new folder for build output. This will generate a Visual Studio solution that you can use to deploy your project. For more info see Microsoft's own [guide](https://docs.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-visual-studio?tabs=hl2).

Set configuration to release, platform to ARM 64 and run on Device

Connect your HoloLens to the PC and go to Debug > Start without debugging
Visual Studio will now build and run your project on the HoloLens. You might have to set your HoloLens to developer mode and receive a PIN code from it to allow building and running.
For more detailed information regarding building from Visual Studio, see: https://docs.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-visual-studio?tabs=hl2

Note, some settings might differ between MRTK and BDK here. Check out this README, the wiki, or [contact us](https://github.com/bouvet/BouvetDevelopmentKit#contact-information) if there is anything you are curious about
