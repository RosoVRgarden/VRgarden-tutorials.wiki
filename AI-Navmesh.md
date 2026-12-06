# VRgarden tutorials: Animating with AI (Unity Navmesh)

1. The Navmesh component allows us to define walkable surfaces for our agents, and we’ll use a script that allows them to walk freely in the space. It’s the only way to create autonomous characters for free. First, create a series of cubes and arrange them so as to create obstacles for your agents. Put them all in one folder (an empty GameObject) called Environment.

<p align="left"><img src="images/navmesh01.jpg"/></p>

2. Download the AI Navigation package from the Package Manager (Unity Registry).

<p align="left"><img src="images/navmesh02.jpg"/></p>

3. Add a Navmesh Surface component to your Environment GameObject and click on Bake. Every time you change the environment, don’t forget to click on Bake.

<p align="left"><img src="images/navmesh03.jpg"/></p>

4. Import the **NavmeshAnimation.unitypackage**. It contains a series of simple characters (male/female), a few standard animations (Humanoid Idle / Walk / Run / Stand Turn) and the Unity StandardClips Controller (see below).

<p align="left"><img src="images/navmesh04.jpg"/>
	<img src="images/navmesh04B.jpg"/></p>

<p align="left"><img src="images/navmesh05.jpg"/></p>

5. Making an animation using a Navmesh is quite tricky. The Unity StandardClips and the Standard animations provide an easy solution (see above). As we enter the game, the Humanoid Idle is activated and when it receives a message from the script (move = true), it enters an animation blend tree. The tree allows us to blend the walk, run and turn animations depending on the velocity it receives from the Navmesh through the parameters velx and vely.

6. As an example, put the Female Casual in the hierarchy and add the Unity StandardClips Controller to the Controller. Then add a script called PlayerMovement.cs. In the Navmesh Agent, change the Stopping Distance to 0.33 and play with the Radius in case the character becomes stuck too often. The script will synchronise the animation and the navmesh by giving the characters some random places to go.

7. There is a more advanced character called the ‘Dude’ that runs smoother (it has more animations). It uses the LocomotionController as a Controller (see the correct configuration below):

<p align="left"><img src="images/navmesh06.jpg"/></p>

8. You can also import a character such as Olivia from Mixamo. Follow the import procedure from the first tutorial, then add the Unity StandardClips to the Controller and the Player Movement script.

9. It’s also possible to define Non-Walkable areas. Create a plane then add a NavmeshSurface. Change the default area to Not Walkable then click on Bake.

<p align="left"><img src="images/navmesh07.jpg"/></p>
<p align="left"><img src="images/navmesh08.jpg"/></p>

10. There are a few paid solutions, ranging from the NPC Populator ($15) to a complete Urban Traffic simulator with cars, buses, bicycles and people ($349). Also check Citizens Pro 2024 ($169) and Population System PRO ($97).</p>

<p align="left"><img src="images/navmesh09.jpg"/></p>

NPC Populator

<p align="left"><img src="images/navmesh10.jpg"/></p>

Urban Traffic simulator

11. Acknowledgement. Thanks to Clockworks Games and LlamAcademy tutorials, in particular the tutorial Root Motion NavMeshAgent Animation for the main script (https://www.youtube.com/watch?v=uAGjKxH4sDQ), which gives autonomy to the agents so they can move around on their own in a smooth way. The idea of using Unity’s standard animations and the StandardClips Controller comes from the NPC Populator (Clockworks Games).

12. Further. A* Pathfinder and Behavior Designer are two paid assets available in the VRgarden. The first is an improvement over patrolling where the characters take different paths. It’s also easier to set up than Navmesh. Behavior Designer allows the creation of a variety of behaviours depending on the characters’ positions and their relations to one another.

