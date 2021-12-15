## Hand Interaction
There are two main kinds of hand interaction in BDK; physical interaction and interaction beams. Physical interaction occurs when your hand gets close enough to an object that can be interacted with. Interaction beam interaction occurs when your hands are not in proximity to an object that can be interacted with and you target an object that can be interacted with with the interaction beam. Most of the BDK examples/prefabs can be interacted with by your hands/interaction beams in some way. 

## Head Gaze Interaction
Head gaze interaction is interactions that are based on the orientation of the HoloLens itself. This is what the original HoloLens used to allow you to target buttons and holograms. If head gaze is activated you can interact with objects by listening to the `OnHololensTransformUpdated` event in `InputManager`.

## Eye Gaze Interaction
Eye gaze interaction is interactions that are based on the where you are looking. This uses the internal eye tracking system built into the HoloLens. If eye gaze is activated you can interact with objects listening to the `OnGazeEnter`, `OnGazeUpdate` and `OnGazeExit` events in `InputManager`.