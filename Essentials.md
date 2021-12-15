To give you a head start developing HoloLens 2 applications, we have developed a set of functionalities that we call the "BDK Essentials. These include a set on usefull [scripts](https://github.com/bouvet/BouvetDevelopmentKit/wiki/Example-Scripts) and examples on how to use them to make [Menus](#menus), [UI Elements](#ui-elements), the [BDK Hololens 2 Prefab](https://github.com/bouvet/BouvetDevelopmentKit/wiki/BDK-Hololens-2-Prefab), and a [Sample scene](#sample-scene)

You can find this as a samples package in the Package Manager.

![samples.png](images/SamplesList.png)

## Sample Scene

The sample scene is a great starting point for testing BDK and a good testbed for developers of BDK. It contains the various different sample menus and is quick and easy to build.

![SampleScene.png](images/SampleScene.png)

## Menus

### Floating Menu

The floating menu is a type of panel that can hold any content or menu. It is simple to add and useful for most applications. By default it is created at a static point in space and can be moved around manually. It can also be set to follow the player.

![FloatingMenu.gif](images/BDK_01_FloatingMenu.gif)

### Hand Menu

The hand menu is another common and simple menu. It can hold several buttons and can be set to attach to either just one hand or both (depending on which triggers its activation first). The menu appears when your palm is facing the HoloLens.

![HandMenu.gif](images/BDK_01_HandMenu_1.gif)

### Clock Menu

The clock menu prefab is an example of a menu that appears where a watch would normally be. By default it only appears on the left hand. It is useful for giving quick information, but not as useful for buttons as hand tracking is not great when hands are overlapping.

![ClockMenu.gif](images/BDK_04_ClockMenu_01.gif)

<!-- Not necessarily a part of this page.

### Color Slider

The color slider prefab is a panel with 3 sliders: color, saturation and brightness. This can be used to set a material color during runtime (for testing purposes).

![ColorSlider.gif](images/BDK_07_PinchSlider_03.gif)
-->

### Drape Menu

The drape menu is a menu that is attached to the left hand and can be accessed by pulling on a tab (see gif below).

![DrapeMenu.gif](images/BDK_03_DrapeMenu_02.gif)

### Overhand Menu

The Overhand Menu will spawn over your palm and will stay there when closing the palm.

![OverHandMenu.gif](images/BDK_05_OverHandMenu_01.gif)

## UI Elements

### GlowInteractableButton

Interactable button is the main button component of BDK. It can be used to activate any piece of code attached to its OnClickEvent. The button glows when being targeted by fingers, interaction beam, head gaze and eye gaze (as long as they are toggled on in InputSettings). This button also comes in a round variety.

![GlowInteractableButton.gif](images/BDK_06_GlowInteractableButton_02.gif)

### Pinch Slider

The slider prefab is a grabbable object that can only be moved along one axis. It has a float output from 0 to 1 based on its position on the bracket. It can be set to snap to the points on the track. You can set the amount of dots the script PinchSlider attached at the base of the prefab.

![Slider.gif](images/BDK_07_PinchSlider_03.gif)

## Holograms

There are also a few useful holograms to help show bounding boxes on grabbable objects.

### Bounding box prefab

A prefab that shows an example of a hologram that gets a bounding box around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).

![image.png](images/BDK_08_Prefabs_BoundingBox_01.gif)

### Bounding box frame prefab

A prefab that shows an example of a hologram that gets a bounding box frame around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).

![image.png](images/BDK_08_Prefabs_BoundingBoxFrame_01.gif)

### TwoHandInteractable

A generic prefab that shows the setup of a Hologram that can be interacted with both hands. This example does not have a bounding box.

![image.png](images/BDK_08_Prefabs_TwoHandInteractable_02.gif)
