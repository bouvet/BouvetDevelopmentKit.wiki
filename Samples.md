[[_TOC_]]

# Adding Samples
You can find the samples package in the Package Manager. There are two different sample packages. 
- The first is Holograms, which has examples of how to use BTK to interact with 3d models.
- The second is UI, which contains several different User Interface examples and menu systems. 

![image.png](/.attachments/image-02fa5850-0c52-4b6a-b5cb-e25626cf85cf.png)

#Holograms
##Bounding box prefab
A prefab that shows an example of a hologram that gets a bounding box around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).
![image.png](/.attachments/image-35abc570-37d0-496f-acd5-8342afd2c34c.png)

##Bounding box frame prefab
A prefab that shows an example of a hologram that gets a bounding box frame around it when the user looks at it (if head or eye tracking cursors are enabled) or moves close to it (if index cursor or interaction beam cursor are enabled).
![image.png](/.attachments/image-a50b8560-5408-44ef-863a-80263647785e.png)

##TwoHandInteractible
A generic prefab that shows the setup of a Hologram that can be interacted with with both hands. This example does not have a bounding box.
![image.png](/.attachments/image-44e1b4b9-9f7d-4287-86e3-c5fcdd45eeec.png)

#UI
##(Glow) Interactible Button
Interactible button is the main button component of BTK. It can be used to activate any piece of code attached to its OnClickEvent. The button glows when being targeted by fingers, interaction beam, head gaze and eye gaze (as long as they are toggled on in InputSettings). This button also comes in a round variety.
![InteractibleButton.gif](/.attachments/InteractibleButton-8cf85300-fa6e-4073-a729-c851f11e2540.gif)

##Floating Menu
The floating menu is the most common menu used with Hololens. This menu can hold much content and can be moved around or follow the player. Useful for most applications.
![FloatingMenu.gif](/.attachments/FloatingMenu-68392d27-3a64-4991-9a86-556ea663d012.gif)

#Hand Menu
The hand menu is the second most common menu for Hololens 2. This menu can hold several buttons and can be set to attatch to either just one hand or both (depending on which triggers its activation first). The menu appears when your palm is facing the Hololens.
![HandMenu.gif](/.attachments/HandMenu-0e2d0190-3133-4858-a12d-5eb4af83ca19.gif)

##Clock Menu
The clock menu prefab is an example of a menu that appears where a watch would normally be. By default it only appears on the left hand.
![ClockMenu.gif](/.attachments/ClockMenu-ba557c09-22ce-4855-a07c-832121c4bfca.gif =400x240)

#Pinch Slider
The slider prefab is a grabbable object that can only be moved along one axis. It has a float output from 0 to 1 based on its position on the bracket. It can be set to snap to the points on the track. You can set the amount of dots the script PinchSlider attached at the base of the prefab.
![Slider.gif](/.attachments/Slider-371efd87-627d-46da-bc3f-c00e0e045f89.gif)

##Color Slider
The color slider prefab is a panel with 3 sliders: color, saturation and brightness. This can be used to set a material color during runtime (for testing purposes).
![ColorSlider.gif](/.attachments/ColorSlider-c7321c80-de71-4562-b31c-f862090c0f8f.gif)

##Drape Menu
The drape menu is a menu that is attached to the left hand and can be accessed by pulling on a tab (see gif below).
![DrapeMenu.gif](/.attachments/DrapeMenu-6b4538d3-7904-4b38-a240-de784817cb5e.gif)
