![](http://i.imgur.com/SGdTnsd.png)

_For a general description of the game, instructions on how to setup the repository and a general overview of the file structure, please refer to the README._

# Overview

This wiki holds information about the general ideas behind this project, which that are hard to explain through the comments in the files. 

# Terminology

* **Map feature**: Any static object in the map. For now we have obstacles, health points, score points and pickups. They can only be created or deleted. 
* **Player / avatar**: The only objects that move, representing each user. They can also be updated.
* **Controller**: A script that is attached to a game object to make it move.
* **Manager**: A manager is responsible to interact with the scene by instantiating and removing game objects.
* **Generator**: A generator is a mirror of a manager in the level builder.


# To contributors

_The documentation describes the state of the project at the date of 8th September 2017._

_After modifying major parts in the logic, you should document them in this wiki. If a specific feature is not yet merged please specify the branch and pull request inside the wiki page and reference the wiki page in the pull request._

__Thank you for your work!__