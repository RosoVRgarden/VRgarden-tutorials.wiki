In many situations, you will want to interact with an object that has physical properties (a rigibody) but once you get to close to that object, it will interact in ways that are unexpected. In other words, if you will need to allow this object to interact with the world but disable the interaction when it is close to you. This is the reason why you need physics layer. 

1. As a test, create two objects, a box and a plane. Once you add a rigidbody to the box, it will bounce on the plane

2. In the inspector, click on default and add layers. 

3. The first layer is called IgnoreCube and the second layer is Cube

4. Go to Project Settings > Physics

5. In the Cube column, untick the IgnoreCube so any object on the IgnoreCube layer will be ignoring objects on the Cube layer