### Steps to import a Blender .fbx into Unity
### 1. Export .fbx from Blender
Make sure the only object in the scene is the one you want to export - **no cameras or lights**

![](https://image.ibb.co/mwrNFG/Screen_Shot_2017_12_08_at_16_18_20.png)

Go to **File -> Export -> FBX (.fbx)** and save the file as you wish.
![](https://image.ibb.co/ee6dCw/Screen_Shot_2017_11_29_at_16_09_30_2.png)

### 2. Import .fbx into Unity
With the Unity Project open, go to the folder **Assets -> Resources -> Models** and import the new FBX asset. Make sure to **rename it** according to the [Naming Conventions](Game-Art-Assets-Naming-Conventions), and to delete the **Materials** folder that was automatically created in the **Models** folder.

![](https://image.ibb.co/h7eLQG/Screen_Shot_2017_11_29_at_16_16_13_2.png)

### 3. Import the model on the import menu
With the new model selected, untick the **Use File Scale** and **Import Materials** , and use the **Scale Factor** to adjust the size that the model should have in Unity (check the [Game Objects Dimensions](Game_Objects_Dimensions) page for the appropriate scale factor).

![](https://image.ibb.co/gsbshw/Screen_Shot_2017_12_08_at_16_27_14.png) ![](https://image.ibb.co/bLzZvG/Screen_Shot_2017_12_08_at_16_27_23.png)

### 4. Create a new prefab
You can create the prefab inside the **Models** folder. 
![](https://image.ibb.co/cNNhhw/Screen_Shot_2017_12_08_at_16_31_57.png)

### 5. Drag & Drop model (.fbx) into new prefab
Self-explanatory ;)

### 6. Reset prefab transforms
With your new prefab selected, you will notice that unity assigns x rotation and scale values. These should be set to the ones that can be seen below (0 for rotation and 1 for scale on all axis).
![](https://image.ibb.co/nL0Gzb/Screen_Shot_2017_11_29_at_16_21_39.png)

### 7. Tag and name the prefab!!
Check the naming conventions and the prefab type and assign it the correct tag.
![](https://image.ibb.co/byfk2w/Screen_Shot_2017_12_08_at_16_34_21.png)

### 8. Move the prefab to the correct folder
It should be in the appropriate folder inside **Assets -> Resources -> Prefabs** 