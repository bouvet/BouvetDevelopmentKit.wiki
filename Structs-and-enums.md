# Introduction

There are several structs and enums used in BTK. These are described here.

## Storage structures

### InputSource

An Input Source is a struct that the important information of each input source. The class contains the public values seen below:

```csharp
    public class InputSource
    {
        public InputSourceKind inputSourceKind;
        public System.Numerics.Vector3 worldPosition;
        public System.Numerics.Quaternion worldRotation;
        public System.Numerics.Vector3 forwardVector;
        public string message;
        public int collidedObjectIdentifier;
        public float pinchDistance;
        public bool active;
    }
```

There is only one of each kind of InputSource. There are several different InputSource kinds.

### InputSettings

The InputSettings struct is explained [here](InputSettings).

## Enums

### InputSourceKind

InputSourceKind is an enum of the different input sources from BTK.

```csharp
    public enum InputSourceKind
    {
        HandLeft = 0,
        HandRight = 1,
        Gaze = 2,
        InteractionBeamLeft = 3,
        InteractionBeamRight = 4,
        Voice = 5,
        None = 6
    }
```

There should be only one representation of each InputSourceKind.

### JointName

There are 26 joints in a hand in BTK. These are defined by the enum below.

```csharp
    public enum JointName
    {
        Palm = 0,
        Wrist = 1,
        ThumbMetacarpal = 2,
        ThumbProximal = 3,
        ThumbDistal = 4,
        ThumbTip = 5,
        IndexMetacarpal = 6,
        IndexProximal = 7,
        IndexIntermediate = 8,
        IndexDistal = 9,
        IndexTip = 10,
        MiddleMetacarpal = 11,
        MiddleProximal = 12,
        MiddleIntermediate = 13,
        MiddleDistal = 14,
        MiddleTip = 15,
        RingMetacarpal = 16,
        RingProximal = 17,
        RingIntermediate = 18,
        RingDistal = 19,
        RingTip = 20,
        LittleMetacarpal = 21,
        LittleProximal = 22,
        LittleIntermediate = 23,
        LittleDistal = 24,
        LittleTip = 25
    }
```

### HandRotationState

Enum of the different hand rotation states. This is seen from the perspective of the HoloLens. i.e. Palm facing towards HoloLens will have HandRotationState.Towards.

```csharp
    public enum HandRotationState
    {
        NotFound = 0,
        SlightlyAway = 1,
        SlightlyTowards = 2,
        Towards = 3,
        Away = 4
    }
```

### CursorState

Enum of the different visual states of the cursors.

```csharp
    public enum CursorState
    {
        None = 0,
        InteractionBeamCursor = 1,
        IndexFingerCursor = 2,
        HeadCursor = 3,
        EyeCursor = 4
    }
```

### HandInteractionMode

Enum of the different hand interaction an object can allow.

```csharp
    public enum HandInteractionMode
    {
        None = 0,
        Right = 1,
        Left = 2,
        Both = 3
    }
```
