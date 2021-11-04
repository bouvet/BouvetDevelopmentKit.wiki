# Overview

Functionality Creator is a class that dynamically generates and deletes the necessary prefabs when you toggle functionality in [Input Settings](/InputSettings). Below is a picture of the class in the inspector. In this scenario the Interaction beam/Hand ray and head gaze cursor have been toggled off.

![image.png](images/image-065a2cc0-ec80-4ecf-94d3-689b8572552b.png)

Here is a picture of the hierarchy with all toggled on, and all toggled off. These game object have been created by FunctionalityCreator.

## Dynamically updated

The fields in InputSettings and the game objects from Functionality Creator are dynamically updated. See examples of different states below.

### All functionality toggled on

Below is are two pictures of Input Settings and Functionality Creator with all the functionality enabled.

Hierarchy:

![image.png](images/image-3b34b099-b8af-4212-be8d-6897ef05279d.png)

Inspector:

![image.png](images/image-4f996c66-223b-4b74-a49c-b05ff6d28ba3.png)

### All functionality toggled off

Below is a picture of both Input Settings and Functionality Creator with no functionality enabled.

Hierarchy:

![image.png](images/image-c6160f0f-666d-447f-9307-16c0b0cc0dbf.png)

Inspector:

![image.png](images/image-18701f96-0389-4023-8c17-577b9c378fe3.png)

## Prefabs

The prefabs listed can be found in the prefabs folder of BouvetToolkit. Feel free to add your own prefabs here as long as they keep the same layout.
