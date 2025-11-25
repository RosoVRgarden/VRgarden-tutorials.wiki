# VRgarden tutorials: Motion Matching

1. Make sure Burst, Mathematics are installed (Package Manager: Unity Registry)

2. Install com.unity.playablegraph-visualizer, com.unity.jobs from the Package Manager. 
Click on Unity registry, click +, add package by name).

3. Install Collections to use with Jobs and Burst compiler (Unity Registry)

4. Install <b>Motion Matching for Unity (MxM)</b> from the Package Manager. MMU is the original package, it's now free on the assets store. Video tutorials are available here: https://www.youtube.com/@animationuprising7107

And here is the user manual: <a href="files/MotionMatching.pdf">Motion Matching</a> 

5. Install <b>Strider</b> (BUT skip the dependencies popup). This tool adds realism to the characters movement.

6. Go to Assets\Plugins\AnimationUprising\Strider\Integrations\StriderMxMIntegration then import StriderBipedMxM integration

7. Install <b>Motion-Matching Locomotion Controller (MMLC)</b> from the Package Manager. MMLC leverages the MxM asset along with several optional animation sets and integrations to provide realistic movements for your projects without having to learn how to configure motion matching yourself. Video tutorials are available here: https://www.youtube.com/results?search_query=Motion-Matching+Locomotion+Controller+(MMLC)

8. Go to <b>Assets\Plugins\Threepeat\MMCLocomotion\Integrations\Strider_Integration</b> and import.

9. Choose any object in the hierarchy. In the Inspector>Layer, click add layer then setup Layer 10 to be GrounderOnly and 11 to be GrounderIgnore (see below).

<p align="left"><img src="images/grounder01.png"/></p>

10. Adjust the layers to <b>GrounderOnly</b> for all the stairs in the environment

<p align="left"><img src="images/grounder02.png"/></p>

11. Adjust the layer to <b>GrounderIgnore</b> for all the NG Character Controller Wrappers.

<p align="left"><img src="images/grounder03.png"/></p>

12. If you see pink materials in the demo scenes: upgrade all materials to URP: Window -> Rendering -> Render Pipeline Converter -> Convert all Built-in Materials to URP

13. Open the relevant demo scene for your configuration to confirm all advertised functions work as expected before moving on to setting up custom characters and behaviours.

14. Install <b>Dreamteck Splines</b>. This tool allows to move characters along splines.

15. Go to Assets\Plugins\Threepeat\MMCLocomotion\Integrations\DreamteckSplines_Integration and import.

16. Open the scene: MMLCCore_ExampleScene_Splines and test the available splines (SplinePurple, SplineGreen or SplineYellow for example)

17. Click on PlayerCharacter > NG Character. 
Double click on NGInputScheme_SplineCinematic1 and choose a spline that you drag into Wanted Spline. See tutorials for more: https://www.youtube.com/results?search_query=MMLC+Dreamteck+Splines

<p align="left"><img src="images/spline01.jpg" width="50%" height="50%"></p>

If you can't find it, NGInputScheme_SplineCinematic1 is in Assets › Plugins > Threepeat › MMCLocomotion › Integrations › Splines.

<p align="left"><img src="images/spline02.jpg" width="50%" height="50%"></p>

18. Create your own spline, go to GameObject>3D Object>Spline Computer and drag it into the Wanted Spline to test. 

<p align="left"><img src="images/spline03.jpg" width="50%" height="50%"></p>
