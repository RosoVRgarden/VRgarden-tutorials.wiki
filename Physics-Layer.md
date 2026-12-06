# VRgarden: Physics Layer

In many situations, you will want to interact with an object that has physical properties (a Rigidbody), but once you get too close to that object, it interacts in unexpected ways. In other words, you need to allow this object to interact with the world but disable the interaction when it is close to you. This is why you need physics layers. 

1. As a test, create two objects, a box and a plane. Once you add a rigidbody to the box, it will bounce on the plane.

<p align="left"><img src="images/physiclayer1.jpg" width=50%></p>

2. In the inspector, click on Default and add layers. 

<p align="left"><img src="images/physiclayer2.jpg" width=50%></p>

3. The first layer is called IgnoreCube and the second layer is called Cube.

<p align="left"><img src="images/physiclayer3.jpg" width=50%></p>

4. Go to Project Settings > Physics

<p align="left"><img src="images/physiclayer4.jpg" width=50%></p>

5. In the Cube column, untick IgnoreCube so that any object on the IgnoreCube layer will ignore objects on the Cube layer.

<p align="left"><img src="images/physiclayer5.jpg" width=50%></p>
 