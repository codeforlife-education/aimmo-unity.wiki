![](http://i.imgur.com/SGdTnsd.png)

_For a general description of the game, instructions on how to setup the repository and a general overview of the file structure, please refer to the README._

# Overview

This wiki holds information about the general ideas behind this project, which are hard to explain through the comments in the files. 

# Terminology

Throughout the code base, the following terms are often used:
* **Map feature**: Any static object in the map. For now we have obstacles, health points, score points and pickups. They can only be created or deleted. 
* **Player / avatar**: The only objects that move, representing each user. They can also be updated.
* **Controller**: A script that is attached to a game object to make it move.
* **Manager**: A manager is responsible to interact with the scene by instantiating and removing game objects.
* **Generator**: A generator is a mirror of a manager in the level builder.


# To contributors

The suggested road map for this repository is the following:
1. **Editor tool**. Work together with the designers on the level builder. Fix all the bugs and make it usable. Make sure that the sprites and the characters look like we want them to look before making any more progress.
2. **Visualiser**. Write more tests and fix the main [issues](https://github.com/ocadotechnology/aimmo-unity/issues).
3. **CI**. Implement some sort of continuous integration. It is crucial to find a way to put the builds in the cloud so that they can be referred to from the back-end. Ideally, we should use TravisCI and Google Cloud Storage. We need to take care of version synchronisation with the back-end as well somehow.
4. **Connection**. Start working on both this repository and the main one and make sure that the format used for the game updates is coherent. At this point we should have the game view in Unity. Also, we should be able to go through the whole cycle of designing a level with the level builder, exporting it, and seeing it just like we designed it.
5. **Back-end**. Once all of this is done, the focus should shift to the [main repository](https://github.com/ocadotechnology/aimmo/).

_The documentation describes the state of the project at the date of 8th September 2017._

_After modifying major parts in the logic, you should document them in this wiki. If a specific feature is not yet merged please specify the branch and pull request inside the wiki page and reference the wiki page in the pull request._

__Thank you for your work!__