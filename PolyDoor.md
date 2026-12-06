# VRgarden Polydoor

Doors in VR are particularly tricky. You can approach them as purely physical objects, using hinges to move them around. As demonstrated in the **VRgarden template**, it works but it is slightly cumbersome as it doesn't replicate the experience of opening a door in the real world. [Fist of Shrimp](https://www.youtube.com/watch?v=doT5O3wRQJY) has found a nice compromise by making the door physical at the beginning then automatic, as an animation that finishes pushing the door. It's a good idea, but the code is rather complicated to implement. An alternative is to use a VR ray to open doors from a distance as an animation, which makes sense if you want to make the VR interaction visible while avoiding complicated code (see the second door in the **VRgarden template**). Recently, I took inspiration from games that use a collider as a responsive area for doors. The equivalent in reality is the motion sensor that reacts to your presence. The code is fairly easy, and I have made it so it can be implemented in any of your projects by letting you choose sliding or rotating doors.

1. In the assets, open the Polydoor scene. The hierarchy presents two examples, **the rotating door** and **the sliding door**. Both are accompanied by their trigger zone. Once you enter the zone, the door opens. To test, you need to tag your XR Origin 'Player' as well when you are ready to use it in your project. Then, use/create a cube tagged 'Player' to check if the doors are working properly. You need to press play then switch to the scene tab to move the cube. 

<p align="left"><img src="images/polydoor1.jpg" width=50%></p>

2. The door itself doesn't have any script attached; the script is on **the trigger zone** object. First, you need to set up the **Box collider** so it opens when you enter the area. In the PolyDoor script, drag the actual door object in the door settings then choose slide or rotate. If it is sliding, you will need to find which axis it slides on (here it is the Z axis) and by how much it is sliding (1.5 here). You will also need to add a Rigidbody (no gravity) to make it work. 

<p align="left"><img src="images/polydoor2.jpg" width=70%></p>

3. If your door is a **rotating** one, the steps are similar, but you need to choose rotate instead of slide, then specify the rotation angle (-90 degrees in this case). Setting up the pivot or anchor of the door is a bit trickier. To do so, you need to put the door in an empty Game Object. Make sure to reset its position, then move the door slightly to the right (to put the anchor on the left) or to the left.

<p align="left"><img src="images/polydoor3.jpg" width=70%></p>

4. First test your door in the Polydoor scene to make sure that you understand how it works, then move the door to your project and test again.

<p align="left"><img src="images/polydoor4.jpg" width=50%></p>

Download the [Polydoor Package](Polydoor.unitypackage). You may need to remove .html from the extension in order to expose the unitypackage extension. 