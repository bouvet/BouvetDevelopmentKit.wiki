# Introduction

There are two main helper classes to help with development with BTK. These are ValueConverter and BdkLogger.

## ValueConverter

ValueConverter is a static class that allows the developer to easily convert between Unity variables and System variables. The hand tracking input is based in the System framework and need to be converted to Unity variables to be used correctly in Unity.

### MakeUnityVector3

Converts a System.Numerics.Vector3 to a UnityEngine.Vector3.

### MakeUnityQuaternion

Converts a System.Numerics.Quaternion to a UnityEngine.Quaternion.

### MakeSystemVector3

Converts a UnityEngine.Vector3 to a System.Numerics.Vector3.

### MakeSystemQuaternion

Converts a UnityEngine.Quaternion to a System.Numerics.Quaternion.

## BdkLogger

BdkLogger is a static class that allows the developer to log debug, warning and error logs to a TextMesh in the HoloLens. Below are a description of the most important methods.

### Log

Log allows the developer to log any information they want. The log is passed a LogSeverity parameter which allows the logs to be filtered by severity if desired.

### LogException

Logs an exception with a custom message as well as the error message.

## LogToTextComponent

Allows the user to log debug and exception logs to a text mesh pro object.

## SystemMessageController

Allows to send messages to the user. These messages appear in front of the user and are dynamically timed and removed after a while.

### AddMessage

AddMessage allows you to send a string that will be displayed to the player.
