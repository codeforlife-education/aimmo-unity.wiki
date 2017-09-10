## Editor setup 

If we want to test the connection with the back-end, the steps are the following:
1. Go to the main scene, which can be found in `Assets/Scenes/Main.unity`.
2. Make sure that there is a game object called Word Controller with the `WorldControl.cs` script attached and a `SocketIOConnection` prefab as its child.
3. Click on the `SocketIOConnection` and in the inspector you'll be able to see the host and port variables.
4. Run the main aimmo game (only working on the [unity branch](https://github.com/ocadotechnology/aimmo/tree/unity)), open it in a browser and 'Save' the game or level you want to visualise in Unity. 
5. Find out in which port is the game running and put that value in the `SocketIOConnection`.
6. Click the play button on Unity, and you should be seeing a map with an avatar moving in it.

## WorldControls