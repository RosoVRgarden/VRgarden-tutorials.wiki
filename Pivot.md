# VRgarden: Changing Pivot
 
1. As an example, create a Cube (GameObject > 3D Object > Cube). Its pivot is at the centre.

<p align="left"><img src="images/pivot01.jpg"/></p>

2. Then create an empty object, and call it ‘Pivot’ (GameObject > Empty Object)

3. Make sure they are both at [0, 0, 0] or reset their position (three-dot menu)</p>

<p align="left"><img src="images/pivot02.jpg"/></p>

4. Put the Cube inside the Pivot object (make it a child)</p>

<p align="left"><img src="images/pivot03.jpg"/></p>

5. The Cube is 1 unit wide and centred, so move it by 0.5 on the X / Y / Z axes</p>

6. Check the Pivot object: it should be at the bottom, on the edge of the cube</p>

7. If you scale / rotate the Pivot object, it will scale / rotate from the new pivot

<p align="left"><img src="images/pivot04.jpg"/></p>

8. Alternatively, you can change the pivot using the pivot tool (in [[scene]]) or, easiest of all, by exporting your object from Rhino centred on [0,0,0].