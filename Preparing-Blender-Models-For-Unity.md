_Last Update: 21/12/2017_

# Grounding pivot point
By default, Blender creates the pivot point for models at the estimated center of the geometry, as seen below:
![](https://preview.ibb.co/cph7hw/pivot.png)

This is not ideal when the models need to be automatically placed above a surface, like a ground plane in Unity. In order to correct this, the model has to be brought up to the desired absolute position. To bring an object to ground level in Blender:
 
1. Press "N" on the Default layout to pop the Transform window up
![](https://image.ibb.co/fi8KvG/n.png) 

2. Translate the object on the z axis (z location) by **half its height** (z dimension)

![](https://image.ibb.co/g16gaG/loc.png)

3. Press **Shift + S** and select the option **"Snap Cursor to Center"**

![](https://image.ibb.co/dARshw/Screen_Shot_2017_12_08_at_16_08_28.png)

4. On the **Tools** panel, **Set Origin** to 3D Cursor

![](https://image.ibb.co/eo6WaG/Screen_Shot_2017_12_08_at_16_09_44.png)

Et voilà! 

![](https://image.ibb.co/e45JNw/Screen_Shot_2017_12_08_at_16_11_11.png)


# Matching the referencial
Unity's "up" is the y axis, whereas Blender uses the z axis as the top, as seen below:
![Unity](https://image.ibb.co/e6YNhw/unity_xyz.png)
_Unity_

![Blender](https://image.ibb.co/jinR9b/blender_xyz.png) 
_Blender_

In order to export blender models into Unity with the right orientation, they need to be rotated **-90º around the x axis**, after correcting the pivot point. To do this:

1. Apply a -90º rotation on the x axis from the **Transform** panel.

![](https://image.ibb.co/gMkraG/Screen_Shot_2017_12_08_at_16_12_48.png)

2. Press **Ctrl + A** and apply **Rotation&Scale**

![](https://image.ibb.co/mWi2FG/Screen_Shot_2017_12_08_at_16_15_01.png)

### The model should be ready to export now!