# VRgarden tutorials: Motion Matching - Spline 

1. You can either install through the procedure explained in the [[MotionMatching Install]] or use the installer in the common folder. 

2. One of the easiest ways to use MotionMatching is to create a spline so the character follows your direction and also adapts the animation to the type of terrain. Open the scene: MMLCCore_ExampleScene_Splines and test the available splines (SplinePurple, SplineGreen or SplineYellow for example)

3. Click on PlayerCharacter > NG Character. 
Double-click on NGInputScheme_SplineCinematic1 and choose a spline that you drag into **Wanted Spline**. See [tutorial](https://www.youtube.com/results?search_query=MMLC+Dreamteck+Splines) for complete information. 

<p align="left"><img src="images/spline01.jpg" width="50%"></p>

If you can't find it, NGInputScheme_SplineCinematic1 is in Assets › Plugins > Threepeat › MMCLocomotion › Integrations › Splines.

<p align="left"><img src="images/spline02.jpg" width="50%"></p>

4. To create your own spline, go to **GameObject>3D Object>Spline Computer** 

<p align="left"><img src="images/spline03.jpg" width="50%"></p>

5. You can choose the type of spline in the preferences, such as Hermite (simple), Bezier, B-Spline and Linear. My favourite is the Bezier spline that you find in Adobe Illustrator. See [User Manual](https://dreamteck-splines.netlify.app/#/./pages/spline_computer_settings/spline_computer_settings) for more information. 

<p align="left"><img src="images/spline04.jpg" width=50%></p>

6. Once you have drawn your spline, drag it into the **Wanted Spline** to test. You may get an error such as Type Unmatched, which means that the spline is not recognised by the NGInputScheme. It's not correct, and it's not yet clear where the issue originates. I suggest restarting or reinstalling Dreamteck Splines for the moment. 

7. Test your animation to see if it works as expected. 

8. If you need your animation to loop, there is no option in the PlayerCharacter; it has to be done in the spline. Select your spline and look for the **Triggers option**. Add a trigger then click on +. Drag the PlayerCharacter into the target box then select Runtime Only and choose the **MMCSplineHelperUtility.RestartSpline** script. At the end of the spline, the script will restart the spline for you.

<p align="left"><img src="images/spline05.jpg" width=80%></p>