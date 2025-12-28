# VRgarden tutorials: Changing Pivot
 
1. As an example, create a Cube, the pivot is at the centre (GameObject &gt; 3D Object)

<p align="left"><img src="images/pivot01.jpg"/></p>

2. Then create an empty object, call it ‘Pivot’ (GameObject &gt; 3D Object)

3. Make sure they are both at [0, 0, 0] or reset their position (3 dotted menu)</p>

<p align="left"><img src="images/pivot02.jpg"/></p>

4. Put the Cube in the Pivot layer (make it a child)</p>

<p align="left"><img src="images/pivot03.jpg"/></p>

5. Cube is 1 and situated in the centre so move it by 0.5 on X / Y / Z axis</p>

6. Check the Pivot layer, it should be at the bottom, on the edge of cube</p>

7. If you scale / rotate the Pivot layer, it will scale / rotate from the new pivot

<p align="left"><img src="images/pivot04.jpg"/></p>

8. Alternatively, you can either change the pivot using the pivot tool (in [[scene]]) or by exporting your object in Rhino by centring it on [0,0,0] which is the easiest.