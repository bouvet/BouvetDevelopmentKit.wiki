- [Samples](#samples)
  - [UI](#ui)
    - [GlowInteractableButton](#glowinteractablebutton)
    - [Floating Menu](#floating-menu)
    - [Hand Menu](#hand-menu)
    - [Clock Menu](#clock-menu)
    - [Pinch Slider](#pinch-slider)
    - [Color Slider](#color-slider)
    - [Drape Menu](#drape-menu)
  - [Holograms](#holograms)
    - [Bounding box prefab](#bounding-box-prefab)
    - [Bounding box frame prefab](#bounding-box-frame-prefab)
    - [TwoHandInteractable](#twohandinteractable)

# Samples

You can find the samples package in the Package Manager. There are three different sample packages.

- UI Prefabs: contains several different User Interface examples and menu systems.
- The first is Holograms, which has examples of how to use BTK to interact with 3d models.

![image.png](images/image-02fa5850-0c52-4b6a-b5cb-e25626cf85cf.png)

## UI

### GlowInteractableButton

Interactable button is the main button component of BTK. It can be used to activate any piece of code attached to its OnClickEvent. The button glows when being targeted by fingers, interaction beam, head gaze and eye gaze (as long as they are toggled on in InputSettings). This button also comes in a round variety.

![GlowInteractableButton.gif](images/InteractableButton-8cf85300-fa6e-4073-a729-c851f11e2540.gif)

### Floating Menu

The floating menu is a type of panel that can hold any content or menu. It is simple to add and useful for most applications. By default it is created at a static point in space and can be moved around manually. It can also be set to follow the player.

![FloatingMenu.gif](images/FloatingMenu-68392d27-3a64-4991-9a86-556ea663d012.gif)

### Hand Menu

The hand menu is another common and simple menu. It can hold several buttons and can be set to attach to either just one hand or both (depending on which triggers its activation first). The menu appears when your palm is facing the HoloLens.

![HandMenu.gif](images/HandMenu-0e2d0190-3133-4858-a12d-5eb4af83ca19.gif)

### Clock Menu

The clock menu prefab is an example of a menu that appears where a watch would normally be. By default it only appears on the left hand.

![ClockMenu.gif](images/ClockMenu-ba557c09-22ce-4855-a07c-832121c4bfca.gif)

### Pinch Slider

The slider prefab is a grabbable object that can only be moved along one axis. It has a float output from 0 to 1 based on its position on the bracket. It can be set to snap to the points on the track. You can set the amount of dots the script PinchSlider attached at the base of the prefab.

![Slider.gif](images/Slider-371efd87-627d-46da-bc3f-c00e0e045f89.gif)

### Color Slider

The color slider prefab is a panel with 3 sliders: color, saturation and brightness. This can be used to set a material color during runtime (for testing purposes).

![ColorSlider.gif](images/ColorSlider-c7321c80-de71-4562-b31c-f862090c0f8f.gif)

### Drape Menu

The drape menu is a menu that is attached to the left hand and can be accessed by pulling on a tab (see gif below).

![DrapeMenu.gif](images/DrapeMenu-6b4538d3-7904-4b38-a240-de784817cb5e.gif)

## Holograms

### Bounding box prefab

A prefab that shows an example of a hologram that gets a bounding box around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).

![image.png](images/image-35abc570-37d0-496f-acd5-8342afd2c34c.png)

### Bounding box frame prefab

A prefab that shows an example of a hologram that gets a bounding box frame around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).

![image.png](images/image-a50b8560-5408-44ef-863a-80263647785e.png)

### TwoHandInteractable

A generic prefab that shows the setup of a Hologram that can be interacted with with both hands. This example does not have a bounding box.

![image.png](images/image-44e1b4b9-9f7d-4287-86e3-c5fcdd45eeec.png)
