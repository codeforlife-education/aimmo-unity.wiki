## Editor setup 

If you want to test the connection with the back-end, the steps are the following:
1. Go to the main scene, which can be found in `Assets/Scenes/Main.unity`.
2. Make sure that there is a game object called World Controller with the `WorldControls.cs` script attached and a `SocketIOController` prefab as a child. It also has another child, something called `VIC`. It stands for Very Important Cube. On the early stages of the development, the scene would not render without an object on it, that's why we added an invisible cube. Do not remove it.
3. Click on the `SocketIOController` and in the inspector you'll be able to see the host and port variables.
4. Run the main aimmo game (only working on the [unity branch](https://github.com/ocadotechnology/aimmo/tree/unity)), open it in a browser and 'Save' the game or level you want to visualise in Unity. A more detailed explanation on how to run it can be found on the repository's [README](https://github.com/ocadotechnology/aimmo/blob/unity/README.md).
5. Find out which port the game is running in and put that value in the `SocketIOController`.
6. Click the play button on Unity, and you should be seeing a map with an avatar moving in it.

## WorldControls